import os
import asyncio
import requests
import json
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, CallbackQueryHandler, filters, ContextTypes

# حل مشكلة __slots__ في Pydroid3
import telegram.ext._updater
telegram.ext._updater.Updater.__slots__ = ()

BOT_TOKEN = '8639759337:AAEb9IJEHpKvs4MSNsZvsQtMLENoBLrdFGo'
CHANNEL_USERNAME = "Zero_free_Online"
DEVELOPER = "@MRDPY"
ADMIN_ID = 7093004518

USERS_FILE = "users.json"
PENDING_FILE = "pending.json"
REJECTED_FILE = "rejected.json"

user_modes = {}
admin_states = {}

def load_json(filename):
    try:
        with open(filename, 'r') as f:
            return json.load(f)
    except:
        return {}

def save_json(filename, data):
    with open(filename, 'w') as f:
        json.dump(data, f)

approved_users = load_json(USERS_FILE)
pending_users = load_json(PENDING_FILE)
rejected_users = load_json(REJECTED_FILE)

def is_approved(user_id):
    return user_id == ADMIN_ID or str(user_id) in approved_users

def is_rejected(user_id):
    return str(user_id) in rejected_users

def subscribe_keyboard():
    return InlineKeyboardMarkup([
        [InlineKeyboardButton("🔔 اشترك في القناة", url=f"https://t.me/{CHANNEL_USERNAME}")],
        [InlineKeyboardButton("✅ تأكيد الاشتراك", callback_data="check_sub")]
    ])

def main_keyboard():
    return InlineKeyboardMarkup([
        [InlineKeyboardButton("🎧 أغنية / صوت", callback_data="mode_song")],
        [InlineKeyboardButton("🎬 فيديو", callback_data="mode_video")]
    ])

def admin_keyboard():
    return InlineKeyboardMarkup([
        [InlineKeyboardButton("📢 إذاعة للكل", callback_data="admin_broadcast")],
        [InlineKeyboardButton("⏳ طلبات الانضمام", callback_data="admin_pending")],
        [InlineKeyboardButton("👥 المقبولين", callback_data="admin_users")],
        [InlineKeyboardButton("🚫 المرفوضين", callback_data="admin_rejected")],
        [InlineKeyboardButton("📊 إحصائيات", callback_data="admin_stats")]
    ])

async def check_subscription(user_id, context):
    if user_id == ADMIN_ID: return True
    try:
        member = await context.bot.get_chat_member(f"@{CHANNEL_USERNAME}", user_id)
        return member.status in ['member', 'administrator', 'creator']
    except:
        return False

def is_url(text):
    return text.startswith(('http://', 'https://', 'www.'))

# ========== رسائل الحالات ==========
async def send_pending_message(update, context):
    user_id = update.effective_user.id
    username = update.effective_user.username or f"id{user_id}"
    first_name = update.effective_user.first_name

    # لو كان مرفوض أو مطرود قبل كدا نحذفه ونرجعه انتظار
    if str(user_id) in rejected_users:
        del rejected_users[str(user_id)]
        save_json(REJECTED_FILE, rejected_users)

    # نضيفه للانتظار + نرسل لك كرت
    if str(user_id) not in pending_users and str(user_id) not in approved_users:
        pending_users[str(user_id)] = {'username': username, 'first_name': first_name}
        save_json(PENDING_FILE, pending_users)
        try:
            text = (
                f'🔔 **طلب انضمام جديد**\n'
                f'━━━━━━━━━━━━━━━━━━\n'
                f'👤 **الاسم:** {first_name}\n'
                f'🆔 **اليوزر:** @{username}\n'
                f'🔢 **الآي دي:** `{user_id}`'
            )
            keyboard = InlineKeyboardMarkup([[
                InlineKeyboardButton("✅ قبول", callback_data=f"admin_approve_{user_id}"),
                InlineKeyboardButton("❌ رفض", callback_data=f"admin_reject_{user_id}")
            ]])
            await context.bot.send_message(
                chat_id=ADMIN_ID,
                text=text,
                parse_mode='Markdown',
                reply_markup=keyboard
            )
        except: pass

    text = (
        f'⏳ **طلبك في انتظار موافقة المالك**\n\n'
        f'عذراً {first_name}، لازم المطور @{DEVELOPER[1:]} يوافق على طلبك أول.'
    )

    if update.message:
        await update.message.reply_text(text, parse_mode='Markdown')
    elif update.callback_query:
        await update.callback_query.edit_message_text(text, parse_mode='Markdown')

async def send_rejected_message(update, context):
    text = f'🚫 **تم رفضك من استعمال البوت**\n\nراجع المطور @{DEVELOPER[1:]}'
    if update.message:
        await update.message.reply_text(text, parse_mode='Markdown')
    elif update.callback_query:
        await update.callback_query.edit_message_text(text, parse_mode='Markdown')

async def send_subscribe_message(update, context):
    first_name = update.effective_user.first_name
    text = (
        f'🔔 **مرحبا {first_name}**\n\n'
        f'✅ **تم قبولك من المالك**\n\n'
        f'⚠️ **الخطوة الأخيرة:** لازم تشترك في القناة\n\n'
        f'👇 دوس "تأكيد الاشتراك" بعد ما تشترك'
    )
    if update.message:
        await update.message.reply_text(text, reply_markup=subscribe_keyboard(), parse_mode='Markdown')
    elif update.callback_query:
        await update.callback_query.edit_message_text(text, reply_markup=subscribe_keyboard(), parse_mode='Markdown')

# ========== تحميل الأغاني والفيديو ==========
async def download_media(query, msg, media_type):
    original_query = query
    if not is_url(query):
        await msg.edit_text(f'🔍 **جاري البحث عن:** `{query}`\n\n⏳ **انتظر...**', parse_mode='Markdown')
        query = f"ytsearch:{query}"
    else:
        await msg.edit_text(f'🔗 **الرابط:** `{original_query}`\n\n⏳ **جاري التحميل...**\n━━━━━━━━━━━━━━━━━━', parse_mode='Markdown')

    if is_url(original_query):
        try:
            api_url = "https://api.cobalt.tools/api/json"
            payload = {
                "url": original_query,
                "audioOnly": media_type == 'song',
                "vCodec": "h264",
                "vQuality": "720"
            }
            r = requests.post(api_url, json=payload, timeout=60)
            data = r.json()
            if data.get('status') in ['stream', 'redirect', 'tunnel']:
                file_url = data['url']
                ext = 'm4a' if media_type == 'song' else 'mp4'
                filename = f"{media_type}.{ext}"
                await msg.edit_text(f'⏳ **جاري تحميل الملف...**', parse_mode='Markdown')
                with requests.get(file_url, stream=True, timeout=180) as r:
                    r.raise_for_status()
                    with open(filename, 'wb') as f:
                        for chunk in r.iter_content(chunk_size=8192):
                            f.write(chunk)
                if os.path.exists(filename) and os.path.getsize(filename) > 10 * 1024:
                    return filename, "تم التحميل"
        except Exception as e:
            print(f"فشل Cobalt: {e}")

    try:
        import yt_dlp
        opts = {
            'noplaylist': True,
            'quiet': True,
            'no_warnings': True,
            'format': 'bestaudio[ext=m4a]/bestaudio/best' if media_type == 'song' else 'best[height<=720][ext=mp4]/best',
            'outtmpl': f'{media_type}.%(ext)s',
            'socket_timeout': 30,
            'retries': 10,
            'http_headers': {'User-Agent': 'Mozilla/5.0 (Linux; Android 13)'},
            'extractor_args': {'youtube': {'player_client': ['android', 'ios']}},
            'default_search': 'ytsearch',
        }
        with yt_dlp.YoutubeDL(opts) as ydl:
            info = ydl.extract_info(query, download=True)
            if 'entries' in info:
                info = info['entries'][0]
            filename = ydl.prepare_filename(info)
            if os.path.exists(filename) and os.path.getsize(filename) > 10 * 1024:
                title = info.get('title', 'بدون عنوان')[:64]
                return filename, title
    except Exception as e:
        error_msg = str(e)
        print(f"فشل yt-dlp: {error_msg}")
        await msg.edit_text(f'❌ **فشل التحميل**\n\n**السبب:** `{error_msg[:200]}`', parse_mode='Markdown')
        return None, None

    await msg.edit_text(f'❌ **فشل التحميل من كل المصادر**', parse_mode='Markdown')
    return None, None

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.message.from_user.id
    first_name = update.message.from_user.first_name

    if is_rejected(user_id):
        await send_rejected_message(update, context)
        return

    if not is_approved(user_id):
        await send_pending_message(update, context)
        return

    if not await check_subscription(user_id, context):
        await send_subscribe_message(update, context)
        return

    user_modes.pop(user_id, None)

    await update.message.reply_text(
        f'✨ **أهلاً {first_name}** ✨\n'
        f'━━━━━━━━━━━━━━━━━━\n'
        f'🤖 **بوت التحميل**\n'
        f'✅ **ارسل رابط أو اكتب: اسم الفنان/ة + الاغنية او مقطع منها** 🗨\n'
        f'✅ **يوتيوب + تيك توك + فيسبوك + انستغرام**\n\n'
        f'👇 **اختار:**',
        parse_mode='Markdown',
        reply_markup=main_keyboard()
    )

async def admin_panel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.message.from_user.id!= ADMIN_ID: return
    await update.message.reply_text(
        f'👨‍💻 **لوحة تحكم المطور**\n━━━━━━━━━━━━━━━━━━\n\n'
        f'📢 إذاعة = رسالة للمقبولين فقط\n'
        f'⏳ طلبات = كروت الأعضاء الجدد\n'
        f'👥 المقبولين = عرض + طرد المشتركين\n'
        f'🚫 المرفوضين = عرض المحظورين',
        reply_markup=admin_keyboard(),
        parse_mode='Markdown'
    )

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    user_id = query.from_user.id
    first_name = query.from_user.first_name
    await query.answer()

    # زر تأكيد الاشتراك
    if query.data == "check_sub":
        if not is_approved(user_id):
            await send_pending_message(update, context)
            return

        if is_rejected(user_id):
            await send_rejected_message(update, context)
            return

        if not await check_subscription(user_id, context):
            await query.answer("❌ لسا ما اشتركت في القناة", show_alert=True)
            return

        user_modes.pop(user_id, None)
        await query.edit_message_text(
            f'✅ **تم تأكيد اشتراكك**\n\n'
            f'✨ **أهلاً {first_name}** ✨\n'
            f'━━━━━━━━━━━━━━━━━━\n'
            f'👇 **اختار:**',
            parse_mode='Markdown',
            reply_markup=main_keyboard()
        )
        return

    if is_rejected(user_id):
        await send_rejected_message(update, context)
        return

    if not is_approved(user_id):
        await send_pending_message(update, context)
        return

    # لوحة المطور
    if query.data.startswith("admin_"):
        if user_id!= ADMIN_ID: return

        if query.data == "admin_stats":
            await query.edit_message_text(
                f'📊 **إحصائيات البوت**\n━━━━━━━━━━━━━━━━━━\n\n'
                f'👥 **المقبولين:** `{len(approved_users)}`\n'
                f'⏳ **قيد الانتظار:** `{len(pending_users)}`\n'
                f'🚫 **المرفوضين:** `{len(rejected_users)}`\n'
                f'🤖 **الحالة:** `شغال 100%`',
                parse_mode='Markdown', reply_markup=admin_keyboard()
            )
        elif query.data == "admin_broadcast":
            admin_states[user_id] = 'waiting_broadcast'
            await query.edit_message_text('📢 **ارسل رسالة الإذاعة**\n\n/cancel للإلغاء', parse_mode='Markdown')
        elif query.data == "admin_users":
            if not approved_users:
                await query.edit_message_text('✅ **مافي أعضاء مقبولين**', parse_mode='Markdown', reply_markup=admin_keyboard())
                return
            text = f'👥 **المقبولين: {len(approved_users)}**\n━━━━━━━━━━━━━━━━━━\n\n'
            buttons = []
            for uid, username in list(approved_users.items())[:20]:
                text += f'`{uid}` - @{username}\n'
                buttons.append([InlineKeyboardButton(f"🗑️ طرد @{username}", callback_data=f"admin_kick_{uid}")])
            buttons.append([InlineKeyboardButton("🔙 رجوع", callback_data="admin_back")])
            await query.edit_message_text(text, parse_mode='Markdown', reply_markup=InlineKeyboardMarkup(buttons))
        elif query.data == "admin_rejected":
            text = f'🚫 **المرفوضين: {len(rejected_users)}**\n━━━━━━━━━━━━━━━━━━\n\n'
            for uid, username in list(rejected_users.items())[:30]:
                text += f'`{uid}` - @{username}\n'
            await query.edit_message_text(text, parse_mode='Markdown', reply_markup=admin_keyboard())
        elif query.data == "admin_pending":
            if not pending_users:
                await query.edit_message_text('✅ **مافي طلبات معلقة**', parse_mode='Markdown', reply_markup=admin_keyboard())
                return
            text = f'⏳ **طلبات الانضمام: {len(pending_users)}**\n━━━━━━━━━━━━━━━━━━\n\nاضغط على الاسم لعرض الكرت:'
            buttons = []
            for uid, data in pending_users.items():
                buttons.append([InlineKeyboardButton(f"👤 {data['first_name']} - @{data['username']}", callback_data=f"admin_view_{uid}")])
            buttons.append([InlineKeyboardButton("🔙 رجوع", callback_data="admin_back")])
            await query.edit_message_text(text, parse_mode='Markdown', reply_markup=InlineKeyboardMarkup(buttons))
        # عرض كرت العضو - هذا اللي طلبته
        elif query.data.startswith("admin_view_"):
            target_id = query.data.split("_")[2]
            if target_id in pending_users:
                data = pending_users[target_id]
                text = (
                    f'👤 **كرت العضو**\n'
                    f'━━━━━━━━━━━━━━━━━━\n'
                    f'**الاسم:** {data["first_name"]}\n'
                    f'**اليوزر:** @{data["username"]}\n'
                    f'**الآي دي:** `{target_id}`'
                )
                keyboard = InlineKeyboardMarkup([[
                    InlineKeyboardButton("✅ قبول", callback_data=f"admin_approve_{target_id}"),
                    InlineKeyboardButton("❌ رفض", callback_data=f"admin_reject_{target_id}")
                ], [InlineKeyboardButton("🔙 رجوع للطلبات", callback_data="admin_pending")]])
                await query.edit_message_text(text, parse_mode='Markdown', reply_markup=keyboard)
        elif query.data.startswith("admin_approve_"):
            target_id = query.data.split("_")[2]
            if target_id in pending_users:
                approved_users[target_id] = pending_users[target_id]['username']
                del pending_users[target_id]
                if target_id in rejected_users: del rejected_users[target_id]
                save_json(USERS_FILE, approved_users)
                save_json(PENDING_FILE, pending_users)
                save_json(REJECTED_FILE, rejected_users)
                await query.edit_message_text(f'✅ **تم قبول العضو**', parse_mode='Markdown', reply_markup=admin_keyboard())
                try:
                    await context.bot.send_message(
                        chat_id=int(target_id),
                        text='🎉 **مبروك تم قبولك من المالك**\n\nاكتب /start عشان تكمل الخطوة الأخيرة'
                    )
                except: pass
        elif query.data.startswith("admin_reject_"):
            target_id = query.data.split("_")[2]
            if target_id in pending_users:
                rejected_users[target_id] = pending_users[target_id]['username']
                del pending_users[target_id]
                save_json(PENDING_FILE, pending_users)
                save_json(REJECTED_FILE, rejected_users)
                await query.edit_message_text(f'❌ **تم رفض العضو**', parse_mode='Markdown', reply_markup=admin_keyboard())
                try:
                    await context.bot.send_message(
                        chat_id=int(target_id),
                        text='🚫 **تم رفضك من استعمال البوت**'
                    )
                except: pass
        # زر الطرد
        elif query.data.startswith("admin_kick_"):
            target_id = query.data.split("_")[2]
            if target_id in approved_users:
                username = approved_users[target_id]
                del approved_users[target_id]
                if target_id in rejected_users: del rejected_users[target_id]
                if target_id in pending_users: del pending_users[target_id]
                save_json(USERS_FILE, approved_users)
                save_json(REJECTED_FILE, rejected_users)
                save_json(PENDING_FILE, pending_users)
                await query.answer(f"✅ تم طرد @{username}", show_alert=True)
                try:
                    await context.bot.send_message(
                        chat_id=int(target_id),
                        text='🗑️ **تم طردك من البوت**\n\nلو تبي ترجع اكتب /start وقدم طلب جديد'
                    )
                except: pass
                # نحدث القائمة
                text = f'👥 **المقبولين: {len(approved_users)}**\n━━━━━━━━━━━━━━━━━━\n\n'
                buttons = []
                for uid, uname in list(approved_users.items())[:20]:
                    text += f'`{uid}` - @{uname}\n'
                    buttons.append([InlineKeyboardButton(f"🗑️ طرد @{uname}", callback_data=f"admin_kick_{uid}")])
                buttons.append([InlineKeyboardButton("🔙 رجوع", callback_data="admin_back")])
                await query.edit_message_text(text, parse_mode='Markdown', reply_markup=InlineKeyboardMarkup(buttons))
                return
        elif query.data == "admin_back":
            await query.edit_message_text(
                f'👨‍💻 **لوحة تحكم المطور**\n━━━━━━━━━━━━━━━━━━\n\n'
                f'📢 إذاعة = رسالة للمقبولين فقط\n'
                f'⏳ طلبات = كروت الأعضاء الجدد\n'
                f'👥 المقبولين = عرض + طرد المشتركين\n'
                f'🚫 المرفوضين = عرض المحظورين',
                reply_markup=admin_keyboard(),
                parse_mode='Markdown'
            )
        return

    if not await check_subscription(user_id, context):
        await send_subscribe_message(update, context)
        return

    # اختيار الوضع
    if query.data == "mode_song":
        user_modes[user_id] = "song"
        await query.edit_message_text(
            '🎧 **وضع الأغاني مفعل**\n━━━━━━━━━━━━━━━━━━\n\n📝 **ارسل رابط أو اكتب:**\n\n`اسم الفنان/ة + الاغنية او مقطع منها` 🗨\n\nمثال: `عمرو دياب تملي معاك`',
            parse_mode='Markdown'
        )
    elif query.data == "mode_video":
        user_modes[user_id] = "video"
        await query.edit_message_text(
            '🎬 **وضع الفيديو مفعل**\n━━━━━━━━━━━━━━━━━━\n\n📝 **ارسل رابط أو اكتب:**\n\n`اسم الفنان/ة + الاغنية او مقطع منها` 🗨',
            parse_mode='Markdown'
        )

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.message.from_user.id
    text = update.message.text.strip()

    if is_rejected(user_id):
        await send_rejected_message(update, context)
        return

    if not is_approved(user_id):
        await send_pending_message(update, context)
        return

    if user_id == ADMIN_ID and admin_states.get(user_id) == 'waiting_broadcast':
        if text == '/cancel':
            admin_states.pop(user_id, None)
            await update.message.reply_text('❌ **تم الإلغاء**', parse_mode='Markdown')
            return

        sent = 0
        for uid in approved_users:
            try:
                await context.bot.send_message(chat_id=int(uid), text=f'📢 **إعلان من الإدارة:**\n\n{text}', parse_mode='Markdown')
                sent += 1
                await asyncio.sleep(0.05)
            except: pass

        admin_states.pop(user_id, None)
        await update.message.reply_text(f'✅ **تم الإرسال لـ {sent} مستخدم مقبول**', parse_mode='Markdown')
        return

    if not await check_subscription(user_id, context):
        await send_subscribe_message(update, context)
        return

    if user_id not in user_modes:
        await update.message.reply_text('⚠️ **اختار من /start أول**', parse_mode='Markdown')
        return

    media_type = user_modes[user_id]
    msg = await update.message.reply_text('⏳ **جاري التحضير...**', parse_mode='Markdown')
    filename, title = await download_media(text, msg, media_type)

    if not filename or not os.path.exists(filename):
        return

    await msg.edit_text(f'📤 **جاري الرفع...**', parse_mode='Markdown')
    file_size = os.path.getsize(filename)

    if file_size > 52428800 or file_size < 10240:
        os.remove(filename)
        await msg.edit_text(f'❌ **حجم الملف غير صالح**\n\nالحجم: {file_size/1024/1024:.2f} MB\n\nالمسموح: من 10KB إلى 50MB', parse_mode='Markdown')
        return

    with open(filename, 'rb') as file:
        if media_type == "song":
            caption = f"🎧 **{title}**"
            await context.bot.send_audio(chat_id=update.message.chat_id, audio=file, caption=caption, parse_mode='Markdown')
        else:
            caption = f"🎬 **{title}**"
            await context.bot.send_video(chat_id=update.message.chat_id, video=file, caption=caption, parse_mode='Markdown', supports_streaming=True)

    os.remove(filename)
    await msg.delete()

def main():
    app = Application.builder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("admin", admin_panel))
    app.add_handler(CallbackQueryHandler(button_handler))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
    print("✅ البوت شغال...")
    app.run_polling(drop_pending_updates=True, allowed_updates=Update.ALL_TYPES)

if __name__ == '__main__':
    main()
