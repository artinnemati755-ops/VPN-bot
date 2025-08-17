# -*- coding: utf-8 -*-    
import asyncio    
import csv    
import datetime as dt    
import logging    
import os    
import re    
import sqlite3    
import uuid    
from contextlib import closing    
from pathlib import Path    
    
from aiogram import Bot, Dispatcher, types    
from aiogram.dispatcher.filters import Text    
from aiogram.utils import executor    
    
# ----------------- تنظیمات پایه -----------------    
API_TOKEN = 8255473037:AAG1wwgM_7RsC_BNnITCAEo7MWhnNu2v2_A")  # ⬅️ توکن ربات    
ADMIN_IDS = {int(x) for x in os.getenv("ADMIN_IDS", "7882576815").split(",")}  # ⬅️ آیدی عددی ادمین‌ها    
CHANNEL_LINK = os.getenv("CHANNEL_LINK", "https://t.me/Azadnetvpn7")    
    
DB_PATH = os.getenv("DB_PATH", "wallet_bot.db")    
    
# تعرفه و لینک‌های اولیه (برای بارگذاری اولیه)    
SEED_PLANS = [    
    {"plan_id": "plan_25", "title": "🪐 25 گیگ / 30 روز", "price": 120_000, "link": "vmess://example-25"},    
    {"plan_id": "plan_50", "title": "⚡ 50 گیگ / 30 روز",  "price": 200_000, "link": "vmess://example-50"},    
    {"plan_id": "plan_100","title": "💫 100 گیگ / 30 روز", "price": 300_000, "link": "vmess://example-100"},    
]    
    
REF_BONUS = 20_000  # پاداش معرف پس از اولین سفارش تاییدشده‌ی زیرمجموعه    
    
# ----------------- لاگ -----------------    
logging.basicConfig(level=logging.INFO)    
log = logging.getLogger("wallet-bot")    
    
bot = Bot(API_TOKEN, parse_mode="HTML")    
dp = Dispatcher(bot)    
    
# ----------------- دیتابیس -----------------    
def db():    
    conn = sqlite3.connect(DB_PATH)    
    conn.row_factory = sqlite3.Row    
    return conn    
    
def init_db():    
    with closing(db()) as conn, conn:    
        c = conn.cursor()    
        c.execute("""CREATE TABLE IF NOT EXISTS users(    
            user_id INTEGER PRIMARY KEY,    
            balance INTEGER NOT NULL DEFAULT 0,    
            ref_code TEXT,    
            referred_by INTEGER,    
            created_at TEXT NOT NULL    
        )""")    
        c.execute("""CREATE TABLE IF NOT EXISTS configs(    
            plan_id TEXT PRIMARY KEY,    
            title TEXT,    
            price INTEGER,    
            link TEXT    
        )""")    
        c.execute("""CREATE TABLE IF NOT EXISTS approvals(    
            approval_id TEXT PRIMARY KEY,    
            user_id INTEGER NOT NULL,    
            context TEXT,    
            tg_chat_id INTEGER,    
            tg_message_id INTEGER,    
            status TEXT NOT NULL DEFAULT 'pending',    
            created_at TEXT NOT NULL    
        )""")    
        c.execute("""CREATE TABLE IF NOT EXISTS orders(    
            order_id TEXT PRIMARY KEY,    
            user_id INTEGER NOT NULL,    
            plan_id TEXT,    
            price INTEGER,    
            status TEXT NOT NULL,    
            approved_at TEXT,    
            link_sent TEXT,    
            expires_at TEXT    
        )""")    
        c.execute("""CREATE TABLE IF NOT EXISTS promo_codes(    
            code TEXT PRIMARY KEY,    
            type TEXT NOT NULL,   -- wallet_credit    
            value INTEGER NOT NULL,    
            max_uses INTEGER,    
            used_count INTEGER NOT NULL DEFAULT 0,    
            active INTEGER NOT NULL DEFAULT 1    
        )""")    
        c.execute("""CREATE TABLE IF NOT EXISTS referrals(    
            user_id INTEGER PRIMARY KEY,           -- زیرمجموعه    
            referred_by INTEGER,                   -- معرف    
            first_order_awarded INTEGER NOT NULL DEFAULT 0    
        )""")    
        # Seed plans if empty    
        cur = c.execute("SELECT COUNT(*) AS n FROM configs")    
        if cur.fetchone()["n"] == 0:    
            for p in SEED_PLANS:    
                c.execute("INSERT OR REPLACE INTO configs(plan_id,title,price,link) VALUES (?,?,?,?)",    
                          (p["plan_id"], p["title"], p["price"], p["link"]))    
    
init_db()    
    
# ----------------- ابزارک‌های DB -----------------    
def ensure_user(user_id: int):    
    with closing(db()) as conn, conn:    
        c = conn.cursor()    
        cur = c.execute("SELECT 1 FROM users WHERE user_id=?", (user_id,))    
        if not cur.fetchone():    
            ref_code = f"REF{user_id}"    
            c.execute("INSERT INTO users(user_id,balance,ref_code,referred_by,created_at) VALUES (?,?,?,?,?)",    
                      (user_id, 0, ref_code, None, dt.datetime.utcnow().isoformat()))    
    
def get_balance(user_id: int) -> int:    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT balance FROM users WHERE user_id=?", (user_id,))    
        row = cur.fetchone()    
        return row["balance"] if row else 0    
    
def add_balance(user_id: int, amount: int):    
    with closing(db()) as conn, conn:    
        conn.execute("UPDATE users SET balance = balance + ? WHERE user_id=?", (amount, user_id))    
    
def deduct_balance(user_id: int, amount: int) -> bool:    
    with closing(db()) as conn, conn:    
        cur = conn.execute("SELECT balance FROM users WHERE user_id=?", (user_id,))    
        row = cur.fetchone()    
        if not row or row["balance"] < amount:    
            return False    
        conn.execute("UPDATE users SET balance = balance - ? WHERE user_id=?", (amount, user_id))    
        return True    
    
def get_plans():    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT plan_id,title,price,link FROM configs ORDER BY price ASC")    
        return [dict(r) for r in cur.fetchall()]    
    
def get_plan(plan_id: str):    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT plan_id,title,price,link FROM configs WHERE plan_id=?", (plan_id,))    
        r = cur.fetchone()    
        return dict(r) if r else None    
    
def create_approval(user_id: int, context: str, tg_chat_id: int, tg_message_id: int):    
    approval_id = uuid.uuid4().hex[:8]    
    with closing(db()) as conn, conn:    
        conn.execute("""INSERT INTO approvals(approval_id,user_id,context,tg_chat_id,tg_message_id,status,created_at)    
                        VALUES(?,?,?,?,?,'pending',?)""",    
                     (approval_id, user_id, context, tg_chat_id, tg_message_id, dt.datetime.utcnow().isoformat()))    
    return approval_id    
    
def get_pending_approvals(limit=50):    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT * FROM approvals WHERE status='pending' ORDER BY created_at ASC LIMIT ?", (limit,))    
        return [dict(r) for r in cur.fetchall()]    
    
def set_approval_status(approval_id: str, status: str):    
    with closing(db()) as conn, conn:    
        conn.execute("UPDATE approvals SET status=? WHERE approval_id=?", (status, approval_id))    
    
def create_order(user_id: int, plan_id: str, price: int, status: str) -> str:    
    order_id = uuid.uuid4().hex[:10]    
    with closing(db()) as conn, conn:    
        conn.execute("""INSERT INTO orders(order_id,user_id,plan_id,price,status,approved_at,link_sent,expires_at)    
                        VALUES(?,?,?,?,?,?,?,?)""",    
                     (order_id, user_id, plan_id, price, status, None, None, None))    
    return order_id    
    
def approve_order_and_set_link(order_id: str, link: str, days: int = 30):    
    now = dt.datetime.utcnow()    
    expires = now + dt.timedelta(days=days)    
    with closing(db()) as conn, conn:    
        conn.execute("""UPDATE orders SET status='approved', approved_at=?, link_sent=?, expires_at=?    
                        WHERE order_id=?""",    
                     (now.isoformat(), link, expires.date().isoformat(), order_id))    
    
def list_user_orders(user_id: int, limit=10):    
    with closing(db()) as conn:    
        cur = conn.execute("""SELECT order_id,plan_id,price,status,approved_at,expires_at    
                              FROM orders WHERE user_id=? ORDER BY rowid DESC LIMIT ?""", (user_id, limit))    
        return [dict(r) for r in cur.fetchall()]    
    
def set_referrer(sub_user: int, ref_user: int):    
    with closing(db()) as conn, conn:    
        # ثبت فقط اگر قبلا نداشته    
        cur = conn.execute("SELECT referred_by FROM referrals WHERE user_id=?", (sub_user,))    
        row = cur.fetchone()    
        if row is None:    
            conn.execute("INSERT INTO referrals(user_id,referred_by,first_order_awarded) VALUES (?,?,0)",    
                         (sub_user, ref_user))    
    
def maybe_award_referrer(first_order_user: int):    
    # اگر این اولین سفارش تاییدشده کاربر است، به معرفش پاداش بده    
    with closing(db()) as conn, conn:    
        cur = conn.execute("SELECT COUNT(*) AS c FROM orders WHERE user_id=? AND status='approved'", (first_order_user,))    
        if cur.fetchone()["c"] == 1:  # تازه اولین بار approved شده    
            cur = conn.execute("SELECT referred_by, first_order_awarded FROM referrals WHERE user_id=?", (first_order_user,))    
            row = cur.fetchone()    
            if row and row["referred_by"] and row["first_order_awarded"] == 0:    
                conn.execute("UPDATE referrals SET first_order_awarded=1 WHERE user_id=?", (first_order_user,))    
                add_balance(row["referred_by"], REF_BONUS)    
                return row["referred_by"]    
    return None    
    
def redeem_promo(code: str, user_id: int) -> int:    
    with closing(db()) as conn, conn:    
        cur = conn.execute("SELECT code,type,value,max_uses,used_count,active FROM promo_codes WHERE code=?", (code,))    
        row = cur.fetchone()    
        if not row or row["active"] == 0:    
            return 0    
        if row["max_uses"] is not None and row["used_count"] >= row["max_uses"]:    
            return 0    
        if row["type"] == "wallet_credit":    
            add_balance(user_id, row["value"])    
            conn.execute("UPDATE promo_codes SET used_count = used_count + 1 WHERE code=?", (code,))    
            return row["value"]    
        return 0    
    
# ----------------- کیبوردها -----------------    
def main_menu():    
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)    
    kb.add("🛒 خرید اشتراک")    
    kb.add("💰 تعرفه اشتراک", "💼 موجودی کیف پول")    
    kb.add("💳 شارژ کیف پول", "🧾 سفارش‌های من")    
    kb.add("📚 آموزش")    
    return kb    
    
def plans_inline_kb():    
    kb = types.InlineKeyboardMarkup(row_width=1)    
    for p in get_plans():    
        kb.add(types.InlineKeyboardButton(p["title"], callback_data=f"plan:{p['plan_id']}"))    
    return kb    
    
def pay_inline_kb(plan_id, price):    
    kb = types.InlineKeyboardMarkup(row_width=1)    
    kb.add(    
        types.InlineKeyboardButton("💳 پرداخت کارت به کارت", callback_data=f"pay_card:{plan_id}:{price}"),    
        types.InlineKeyboardButton("💼 پرداخت با کیف پول", callback_data=f"pay_wallet:{plan_id}:{price}"),    
    )    
    return kb    
    
def admin_approval_kb(approval_id: str, plan_id: str = None):    
    kb = types.InlineKeyboardMarkup(row_width=2)    
    kb.add(    
        types.InlineKeyboardButton("✅ تایید", callback_data=f"admin_approve:{approval_id}"),    
        types.InlineKeyboardButton("❌ رد", callback_data=f"admin_reject:{approval_id}"),    
    )    
    # QuickLinks از روی configs    
    row = []    
    for p in get_plans():    
        row.append(types.InlineKeyboardButton(f"🔗 {p['plan_id']}", callback_data=f"admin_quicklink:{approval_id}:{p['plan_id']}"))    
        if len(row) == 2:    
            kb.row(*row)    
            row = []    
    if row:    
        kb.row(*row)    
    return kb    
    
# ----------------- متون -----------------    
def card_text(card="—"):    
    return (    
        "🧾 لطفاً مبلغ را به کارت زیر واریز کنید و «رسید» را برای همین چت ارسال نمایید:\n\n"    
        f"<b>کارت:</b> <code>{card}</code>\n"    
        "پس از ارسال رسید، ادمین آن را بررسی و تایید می‌کند ✅"    
    )    
    
def prices_text():    
    lines = ["💰 <b>تعرفه اشتراک‌ها</b>"]    
    for p in get_plans():    
        lines.append(f"{p['title']} — <b>{p['price']:,}</b> تومان")    
    lines.append("")    
    lines.append("برای خرید، گزینه «🛒 خرید اشتراک» را بزنید.")    
    return "\n".join(lines)    
    
# ----------------- حافظه کوتاه مدت (فقط برای حالت انتظار لینک ادمین) -----------------    
admin_waiting_link = {}  # admin_id -> approval_id    
    
# ----------------- هندلرها -----------------    
@dp.message_handler(commands=["start"])    
async def cmd_start(m: types.Message):    
    ensure_user(m.from_user.id)    
    
    # referral? formats: /start REF12345  or  /start ref=REF12345    
    ref = None    
    if m.text and len(m.text.split()) > 1:    
        token = m.text.split(maxsplit=1)[1].strip()    
        mref = re.search(r"(REF\d+)", token, flags=re.IGNORECASE)    
        if mref:    
            ref_code = mref.group(1).upper().replace("REF", "")    
            try:    
                ref_user = int(ref_code)    
                if ref_user != m.from_user.id:    
                    set_referrer(m.from_user.id, ref_user)    
                    ref = ref_user    
            except:    
                pass    
    
    hello = "به ربات خوش آمدید ✨"    
    if ref:    
        hello += f"\n👥 کد معرف ثبت شد."    
    await m.answer(hello + "\nاز منوی زیر یک گزینه را انتخاب کنید.", reply_markup=main_menu())    
    
@dp.message_handler(commands=["admin"])    
async def cmd_admin(m: types.Message):    
    if m.from_user.id not in ADMIN_IDS:    
        return    
    pend = len(get_pending_approvals())    
    kb = types.InlineKeyboardMarkup()    
    kb.add(types.InlineKeyboardButton(f"🧾 درخواست‌های در انتظار ({pend})", callback_data="admin_list_pending"))    
    kb.add(types.InlineKeyboardButton("📤 خروجی CSV سفارش‌ها", callback_data="admin_export_csv"))    
    await m.answer("پنل ادمین:", reply_markup=kb)    
    
@dp.callback_query_handler(Text(equals="admin_list_pending"))    
async def admin_list_pending_cb(c: types.CallbackQuery):    
    if c.from_user.id not in ADMIN_IDS:    
        await c.answer("ادمین نیستید.", show_alert=True); return    
    items = get_pending_approvals()    
    if not items:    
        await c.message.answer("درخواست معوقی نداریم ✅")    
    for it in items:    
        cap = f"🧾 رسید از کاربر <code>{it['user_id']}</code>\nContext: <code>{it['context']}</code>\nID: <code>{it['approval_id']}</code>"    
        await c.message.answer(cap, reply_markup=admin_approval_kb(it["approval_id"]))    
    await c.answer()    
    
@dp.callback_query_handler(Text(equals="admin_export_csv"))    
async def admin_export_csv(c: types.CallbackQuery):    
    if c.from_user.id not in ADMIN_IDS:    
        await c.answer("ادمین نیستید.", show_alert=True); return    
    # ساخت CSV ساده از سفارش‌ها    
    path = Path("orders_export.csv")    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT order_id,user_id,plan_id,price,status,approved_at,expires_at FROM orders ORDER BY rowid")    
        rows = cur.fetchall()    
    with path.open("w", newline="", encoding="utf-8") as f:    
        w = csv.writer(f)    
        w.writerow(["order_id","user_id","plan_id","price","status","approved_at","expires_at"])    
        for r in rows:    
            w.writerow([r["order_id"], r["user_id"], r["plan_id"], r["price"], r["status"], r["approved_at"], r["expires_at"]])    
    await c.message.answer_document(types.InputFile(path))    
    await c.answer("تهیه شد.")    
    
@dp.message_handler(commands=["help"])    
async def cmd_help(m: types.Message):    
    await m.answer(    
        "دستورات مفید:\n"    
        "/start - شروع و ثبت کد معرف\n"    
        "/menu - نمایش منو\n"    
        "/prices - تعرفه‌ها\n"    
        "/balance - موجودی\n"    
        "/buy - خرید اشتراک\n"    
        "/redeem CODE - وارد کردن کد تخفیف/شارژ\n"    
        "/my_subscriptions - نمایش وضعیت اشتراک‌ها\n"    
        "/admin - پنل ادمین (فقط مدیر)"    
    )    
    
@dp.message_handler(commands=["menu"])    
async def cmd_menu(m: types.Message):    
    await m.answer("منو:", reply_markup=main_menu())    
    
@dp.message_handler(commands=["prices"])    
async def cmd_prices(m: types.Message):    
    await m.answer(prices_text())    
    
@dp.message_handler(commands=["balance"])    
async def cmd_balance(m: types.Message):    
    ensure_user(m.from_user.id)    
    await m.answer(f"💼 موجودی شما: <b>{get_balance(m.from_user.id):,}</b> تومان")    
    
@dp.message_handler(commands=["buy"])    
async def cmd_buy(m: types.Message):    
    await m.answer("پلن مورد نظر را انتخاب کنید:", reply_markup=plans_inline_kb())    
    
@dp.message_handler(commands=["redeem"])    
async def cmd_redeem(m: types.Message):    
    ensure_user(m.from_user.id)    
    parts = m.text.split(maxsplit=1)    
    if len(parts) < 2:    
        await m.reply("کد را به صورت: <code>/redeem CODE</code> ارسال کنید.")    
        return    
    code = parts[1].strip()    
    val = redeem_promo(code, m.from_user.id)    
    if val > 0:    
        await m.reply(f"✅ {val:,} تومان به کیف پول شما اضافه شد!")    
    else:    
        await m.reply("❌ کد نامعتبر یا منقضی است.")    
    
@dp.message_handler(Text(equals="📚 آموزش"))    
async def show_education(m: types.Message):    
    await m.answer(f"📚 آموزش و اطلاع‌رسانی:\n{CHANNEL_LINK}")    
    
@dp.message_handler(Text(equals="💰 تعرفه اشتراک"))    
async def show_prices(m: types.Message):    
    await m.answer(prices_text())    
    
@dp.message_handler(Text(equals="💼 موجودی کیف پول"))    
async def show_balance_btn(m: types.Message):    
    await m.answer(f"💼 موجودی شما: <b>{get_balance(m.from_user.id):,}</b> تومان")    
    
@dp.message_handler(Text(equals="🧾 سفارش‌های من"))    
async def my_orders_btn(m: types.Message):    
    items = list_user_orders(m.from_user.id, 10)    
    if not items:    
        await m.answer("هنوز سفارشی ثبت نکرده‌اید.")    
        return    
    lines = ["🧾 آخرین سفارش‌ها:"]    
    for it in items:    
        rem = ""    
        if it["status"] == "approved" and it["expires_at"]:    
            try:    
                d = dt.datetime.strptime(it["expires_at"], "%Y-%m-%d").date()    
                days_left = (d - dt.date.today()).days    
                rem = f" — ⏳ {days_left} روز باقی‌مانده" if days_left >= 0 else " — ⛔️ منقضی شده"    
            except:    
                pass    
        lines.append(f"• {it['order_id']} | {it['plan_id']} | {it['price']:,} | {it['status']}{rem}")    
    await m.answer("\n".join(lines))    
    
@dp.message_handler(Text(equals="🛒 خرید اشتراک"))    
async def buy_subscription(m: types.Message):    
    await m.answer("پلن مورد نظر را انتخاب کنید:", reply_markup=plans_inline_kb())    
    
@dp.message_handler(Text(equals="💳 شارژ کیف پول"))    
async def topup_wallet(m: types.Message):    
    await m.answer("برای شارژ کیف پول می‌توانید از کدهای هدیه (/redeem) استفاده کنید یا با ادمین هماهنگ شوید.\n"    
                   "در نسخه حرفه‌ای می‌توانید برای شارژ، رسید کارت به کارت هم ارسال کنید و ما تایید می‌کنیم.")    
    # برای سادگی، شارژ کیف پول از مسیر رسید کارت به کارت نیز پشتیبانی می‌شود: کاربر رسید بفرستد و در متن بنویسد: topup:AMOUNT    
    
# ----------------- انتخاب پلن -----------------    
@dp.callback_query_handler(lambda c: c.data.startswith("plan:"))    
async def choose_plan(c: types.CallbackQuery):    
    plan_id = c.data.split(":")[1]    
    p = get_plan(plan_id)    
    if not p:    
        await c.answer("پلن یافت نشد.", show_alert=True); return    
    txt = f"پلن انتخابی شما:\n<b>{p['title']}</b>\nمبلغ: <b>{p['price']:,}</b> تومان\n\n"    
    txt += "روش پرداخت را انتخاب کنید:"    
    await c.message.answer(txt, reply_markup=pay_inline_kb(plan_id, p["price"]))    
    await c.answer()    
    
# ----------------- پرداخت با کیف پول -----------------    
@dp.callback_query_handler(lambda c: c.data.startswith("pay_wallet:"))    
async def pay_wallet(c: types.CallbackQuery):    
    _, plan_id, price_str = c.data.split(":")    
    price = int(price_str)    
    uid = c.from_user.id    
    ensure_user(uid)    
    if deduct_balance(uid, price):    
        # ساخت سفارش تاییدشده با لینک پیشفرض    
        order_id = create_order(uid, plan_id, price, "approved")    
        link = (get_plan(plan_id) or {}).get("link")    
        approve_order_and_set_link(order_id, link or "—", days=30)    
        await c.message.answer("✅ خرید با کیف پول موفق بود!\n📁 لینک کانفیگ شما:\n<code>{}</code>".format(link or "—"))    
        # ارزیابی پاداش معرف (اگر اولین خرید تاییدشده باشد)    
        ref_awarded_to = maybe_award_referrer(uid)    
        if ref_awarded_to:    
            try:    
                await bot.send_message(ref_awarded_to, f"🎁 تبریک! به خاطر اولین خرید زیرمجموعه‌تان، {REF_BONUS:,} تومان هدیه گرفتید.")    
            except:    
                pass    
    else:    
        await c.message.answer(f"❌ موجودی کافی نیست. موجودی فعلی: <b>{get_balance(uid):,}</b> تومان")    
    await c.answer()    
    
# ----------------- پرداخت کارت به کارت + ارسال رسید -----------------    
@dp.callback_query_handler(lambda c: c.data.startswith("pay_card:"))    
async def pay_card(c: types.CallbackQuery):    
    _, plan_id, price_str = c.data.split(":")    
    price = int(price_str)    
    uid = c.from_user.id    
    ensure_user(uid)    
    # ساخت سفارش «در انتظار پرداخت»    
    order_id = create_order(uid, plan_id, price, "awaiting_receipt")    
    await c.message.answer(    
        f"✅ سفارش شما ثبت شد. (کد: <code>{order_id}</code>)\n"    
        f"🔢 مبلغ: <b>{price:,}</b> تومان\n\n"    
        + card_text("—")    
        + "\n\nپس از ارسال رسید، ادمین بررسی و تایید خواهد کرد."    
    )    
    await c.answer()    
    
# ----------------- دریافت رسید (عکس/فایل/متن) -----------------    
@dp.message_handler(content_types=types.ContentType.ANY)    
async def handle_any(m: types.Message):    
    # اگر متن حاوی topup:AMOUNT باشد یعنی شارژ کیف پول    
    if m.text:    
        mt = m.text.strip()    
        mt_low = mt.lower()    
        if mt_low.startswith("topup:"):    
            digits = re.sub(r"\\D+", "", mt_low.split(":", 1)[1])    
            if digits:    
                amount = int(digits)    
                approval_id = create_approval(m.from_user.id, f"topup:{amount}", m.chat.id, m.message_id)    
                # ارسال برای همه ادمین‌ها    
                for admin_id in ADMIN_IDS:    
                    try:    
                        await bot.send_message(admin_id,    
                                               f"🧾 رسید شارژ کیف پول از <code>{m.from_user.id}</code>\n"    
                                               f"مبلغ: <b>{amount:,}</b>\n"    
                                               f"Approval ID: <code>{approval_id}</code>",    
                                               reply_markup=admin_approval_kb(approval_id))    
                    except:    
                        pass    
                await m.answer("✅ رسید شارژ ثبت شد و در صف بررسی است.")    
                return    
    
    # اگر رسانه/رسید خرید پلن باشد (سفارش قبلا ثبت شده)    
    # برای سادگی، از آخرین سفارش «awaiting_receipt» همین کاربر استفاده می‌کنیم    
    with closing(db()) as conn:    
        cur = conn.execute("""SELECT order_id,plan_id,price FROM orders    
                              WHERE user_id=? AND status='awaiting_receipt'    
                              ORDER BY rowid DESC LIMIT 1""", (m.from_user.id,))    
        row = cur.fetchone()    
    
    if row:    
        approval_id = create_approval(m.from_user.id, f"buy:{row['plan_id']}:{row['price']}:{row['order_id']}", m.chat.id, m.message_id)    
        # فوروارد به ادمین‌ها    
        caption = (f"🧾 رسید خرید از کاربر <code>{m.from_user.id}</code>\n"    
                   f"Context: <code>buy:{row['plan_id']}:{row['price']}:{row['order_id']}</code>\n"    
                   f"Approval ID: <code>{approval_id}</code>")    
        for admin_id in ADMIN_IDS:    
            try:    
                if m.photo:    
                    await bot.send_photo(admin_id, m.photo[-1].file_id, caption=caption, reply_markup=admin_approval_kb(approval_id))    
                elif m.document:    
                    await bot.send_document(admin_id, m.document.file_id, caption=caption, reply_markup=admin_approval_kb(approval_id))    
                else:    
                    await bot.send_message(admin_id, caption, reply_markup=admin_approval_kb(approval_id))    
            except:    
                pass    
        await m.answer("✅ رسید شما ثبت شد و در صف بررسی است.")    
    
# ----------------- ادمین: رد / تایید -----------------    
@dp.callback_query_handler(lambda c: c.data.startswith("admin_reject:"))    
async def admin_reject(c: types.CallbackQuery):    
    if c.from_user.id not in ADMIN_IDS:    
        await c.answer("ادمین نیستید.", show_alert=True); return    
    _, approval_id = c.data.split(":")    
    set_approval_status(approval_id, "rejected")    
    await c.message.edit_reply_markup()    
    await c.answer("رد شد.")    
    
@dp.callback_query_handler(lambda c: c.data.startswith("admin_approve:"))    
async def admin_approve(c: types.CallbackQuery):    
    if c.from_user.id not in ADMIN_IDS:    
        await c.answer("ادمین نیستید.", show_alert=True); return    
    _, approval_id = c.data.split(":")    
    admin_waiting_link[c.from_user.id] = approval_id    
    await c.message.reply(    
        "✅ رسید تأیید شد.\n"    
        "🔗 حالا لینک سفارشی را همینجا بفرستید یا از QuickLinkها استفاده کنید.\n"    
        f"<i>Approval ID:</i> <code>{approval_id}</code>"    
    )    
    await c.answer()    
    
@dp.callback_query_handler(lambda c: c.data.startswith("admin_quicklink:"))    
async def admin_quicklink(c: types.CallbackQuery):    
    if c.from_user.id not in ADMIN_IDS:    
        await c.answer("ادمین نیستید.", show_alert=True); return    
    _, approval_id, plan_id = c.data.split(":")    
    # با لینک همان پلن ارسال کن    
    p = get_plan(plan_id)    
    link = (p or {}).get("link")    
    await finalize_approval_send_link(approval_id, link, c)    
    await c.answer("ارسال شد.")    
    
@dp.message_handler(lambda m: m.from_user.id in ADMIN_IDS)    
async def admin_paste_link(m: types.Message):    
    # اگر ادمین در حالت انتظار لینک برای approval باشد    
    approval_id = admin_waiting_link.get(m.from_user.id)    
    if not approval_id:    
        return  # پیام ادمین معمولی را نادیده بگیر    
    text = m.text or ""    
    # استخراج لینکی مثل vmess/vless/trojan/http(s)    
    match = re.search(r"(vmess://\\S+|vless://\\S+|trojan://\\S+|https?://\\S+)", text)    
    link = match.group(0) if match else text.strip()    
    if not link:    
        await m.reply("هیچ لینکی تشخیص داده نشد. لطفاً دوباره ارسال کنید.")    
        return    
    await finalize_approval_send_link(approval_id, link, m)    
    
async def finalize_approval_send_link(approval_id: str, link: str, event):    
    # event می‌تواند Message یا CallbackQuery باشد    
    with closing(db()) as conn:    
        cur = conn.execute("SELECT user_id, context FROM approvals WHERE approval_id=?", (approval_id,))    
        appr = cur.fetchone()    
        if not appr:    
            # پاک‌سازی وضعیت ادمین    
            for k,v in list(admin_waiting_link.items()):    
                if v == approval_id:    
                    admin_waiting_link.pop(k, None)    
            if hasattr(event, "answer"):    
                await event.answer("درخواست پیدا نشد.", show_alert=True)    
            else:    
                await event.reply("درخواست پیدا نشد.")    
            return    
    
    user_id = appr["user_id"]    
    context = appr["context"] or ""    
    # اگر topup بود، شارژ کیف پول    
    if context.startswith("topup:"):    
        amount = int(context.split(":")[1])    
        add_balance(user_id, amount)    
        await bot.send_message(user_id, f"✅ پرداخت شما تأیید شد.\n💼 کیف پول شما به اندازه <b>{amount:,}</b> تومان شارژ شد.")    
    elif context.startswith("buy:"):    
        # buy:plan:price:order_id    
        parts = context.split(":")    
        plan_id, price, order_id = parts[1], int(parts[2]), parts[3]    
        approve_order_and_set_link(order_id, link, days=30)    
        await bot.send_message(user_id, f"✅ پرداخت شما تأیید شد.\n📁 لینک سرویس:\n<code>{link}</code>")    
        # پاداش معرف اگر اولین خرید تاییدشده است    
        ref_awarded_to = maybe_award_referrer(user_id)    
        if ref_awarded_to:    
            try:    
                await bot.send_message(ref_awarded_to, f"🎁 تبریک! به خاطر اولین خرید زیرمجموعه‌تان، {REF_BONUS:,} تومان هدیه گرفتید.")    
            except:    
                pass    
    else:    
        await bot.send_message(user_id, f"✅ تایید شد.\n📎 لینک:\n<code>{link}</code>")    
    
    # تغییر وضعیت approval    
    set_approval_status(approval_id, "approved")    
    
    # پاک کردن حالت انتظار ادمین    
    for k,v in list(admin_waiting_link.items()):    
        if v == approval_id:    
            admin_waiting_link.pop(k, None)    
    
    # فیدبک به ادمین    
    if isinstance(event, types.CallbackQuery):    
        await event.message.edit_reply_markup()    
        await event.message.reply("ارسال شد ✅")    
    else:    
        await event.reply("ارسال شد ✅")    
    
# ----------------- نمایش وضعیت اشتراک‌ها -----------------    
@dp.message_handler(commands=["my_subscriptions"])    
async def my_subs(m: types.Message):    
    items = list_user_orders(m.from_user.id, 20)    
    if not items:    
        await m.answer("هیچ اشتراکی برای شما ثبت نشده است.")    
        return    
    lines = ["🧾 وضعیت اشتراک‌ها:"]    
    for it in items:    
        line = f"• {it['order_id']} | {it['plan_id']} | {it['price']:,} | {it['status']}"    
        if it["status"] == "approved" and it["expires_at"]:    
            try:    
                d = dt.datetime.strptime(it["expires_at"], "%Y-%m-%d").date()    
                days_left = (d - dt.date.today()).days    
                line += f" — تا {it['expires_at']} (⏳ {days_left} روز)"    
            except:    
                pass    
        lines.append(line)    
    await m.answer("\n".join(lines))    
    
# ----------------- اجرای ربات -----------------    
if __name__ == "__main__":    
    print("🤖 Pro Bot started... DB:", DB_PATH)    
    executor.start_polling(dp, skip_updates=True)    
