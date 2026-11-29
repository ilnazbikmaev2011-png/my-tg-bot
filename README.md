bot.py
import asyncio
import random
import qrcode
import io
import aiohttp
from aiogram import Bot, Dispatcher, F
from aiogram.types import Message, ChatPermissions, InlineKeyboardMarkup, InlineKeyboardButton, BufferedInputFile, CallbackQuery
from aiogram.filters import Command
from aiogram.utils.keyboard import InlineKeyboardBuilder

# ВСТАВЬ СЮДА СВОЙ НОВЫЙ ТОКЕН
BOT_TOKEN = " 8735993768:AAHq5Vl9JIAr5yeBSh7o8pHPI1JlqMs4H_M"

bot = Bot(BOT_TOKEN)
dp = Dispatcher()

# --- ГЛАВНОЕ МЕНЮ ---
@dp.message(Command("start"))
async def start(message: Message):
    await message.answer(
        "🤖 **Мой Крутой Бот-Комбайн**\n\n"
        "🎮 **Игры:**\n"
        ".flip — монетка\n"
        ".roll — число от 1 до 100\n"
        ".ball [вопрос] — шар предсказаний\n"
        ".revo — русская рулетка (реплай)\n"
        ".xox — крестики-нолики (в личке)\n\n"
        "🛡 **Модерация (для админов):**\n"
        ".mute — мут (реплай)\n"
        ".unmute — размут (реплай)\n"
        ".spam [текст] — спамит текстом (5 раз)\n"
        ".haha — спамит смехом\n\n"
        "🛠 **Утилиты:**\n"
        ".info — инфо о собеседнике (реплай)\n"
        ".qr [текст] — делает QR-код\n"
        ".meme — случайный мем\n"
        ".type [текст] — печатает текст по буквам\n\n"
        "✍️ **Текст (реплай на сообщение):**\n"
        ".bold — жирный\n"
        ".italic — курсив\n"
        ".mono — моноширинный\n"
        ".crossed — зачеркнутый"
    )

# --- ИГРЫ ---
@dp.message(F.text.lower() == ".flip")
async def flip(message: Message):
    await message.reply(f"🪙 {random.choice(['Орел', 'Решка'])}")

@dp.message(F.text.lower() == ".roll")
async def roll(message: Message):
    await message.reply(f"🎲 Выпало: {random.randint(1, 100)}")

@dp.message(F.text.lower().startswith(".ball "))
async def ball(message: Message):
    answers = ["Да.", "Нет.", "Возможно.", "Спроси позже.", "100%", "Даже не думай.", "Определенно да!"]
    await message.reply(f"🔮 {random.choice(answers)}")

@dp.message(F.text.lower() == ".revo")
async def revo(message: Message):
    if not message.reply_to_message:
        return await message.reply("Ответь на сообщение того, кого хочешь убить в рулетке.")
    if random.randint(1, 6) == 1:
        try:
            await bot.restrict_chat_member(
                chat_id=message.chat.id, 
                user_id=message.reply_to_message.from_user.id,
                permissions=ChatPermissions(can_send_messages=False),
                until_date=60
            )
            await message.reply("💥 БАХ! Пуля оказалась в патроннике. Собеседник в муте на 1 минуту.")
        except:
            await message.reply("💥 БАХ! Но я не админ, чтобы замутить.")
    else:
        await message.reply("🔫 Щелчок... Пустой патрон. Тебе повезло.")

# --- КРЕСТИКИ-НОЛИКИ ---
board = [" "] * 9
@dp.message(F.text.lower() == ".xox")
async def start_xox(message: Message):
    global board
    board = [" "] * 9
    await message.reply("Игра началась! Ты играешь за ❌\nБот за ⭕", reply_markup=get_xox_keyboard())

def get_xox_keyboard():
    kb = InlineKeyboardBuilder()
    for i in range(9):
        text = board[i] if board[i] != " " else "⬜"
        kb.button(text=text, callback_data=f"xox_{i}")
    kb.adjust(3)
    return kb.as_markup()

@dp.callback_query(F.data.startswith("xox_"))
async def handle_xox(callback: CallbackQuery):
    global board
    idx = int(callback.data.split("_")[1])
    
    if board[idx] != " ":
        return await callback.answer("Эта клетка уже занята!")
    
    board[idx] = "❌"
    
    if check_win("❌"):
        await callback.message.edit_text("🎉 Ты победил!", reply_markup=None)
        return
    
    empty = [i for i, v in enumerate(board) if v == " "]
    if empty:
        bot_move = random.choice(empty)
        board[bot_move] = "⭕"
    
    if check_win("⭕"):
        await callback.message.edit_text("🤖 Бот победил!", reply_markup=None)
        return
    
    if " " not in board:
        await callback.message.edit_text("🤝 Ничья!", reply_markup=None)
        return

    await callback.message.edit_reply_markup(reply_markup=get_xox_keyboard())

def check_win(s):
    wins = [(0,1,2),(3,4,5),(6,7,8),(0,3,6),(1,4,7),(2,5,8),(0,4,8),(2,4,6)]
    return any(board[a]==board[b]==board[c]==s for a,b,c in wins)

# --- МОДЕРАЦИЯ И СПАМ ---
@dp.message(F.text.lower() == ".mute")
async def mute(message: Message):
    if not message.reply_to_message:
        return await message.reply("Ответь на сообщение.")
    try:
        await bot.restrict_chat_member(message.chat.id, message.reply_to_message.from_user.id, ChatPermissions(can_send_messages=False))
        await message.reply("🔇 Замучен.")
    except:
        await message.reply("Нет прав.")

@dp.message(F.text.lower() == ".unmute")
async def unmute(message: Message):
    if not message.reply_to_message:
        return await message.reply("Ответь на сообщение.")
    try:
        await bot.restrict_chat_member(message.chat.id, message.reply_to_message.from_user.id, ChatPermissions(can_send_messages=True))
        await message.reply("🔊 Размучен.")
    except:
        await message.reply("Нет прав.")

@dp.message(F.text.lower().startswith(".spam "))
async def spam(message: Message):
    text = message.text[6:]
    for _ in range(5):
        await message.answer(text)
        await asyncio.sleep(0.5)

@dp.message(F.text.lower() == ".haha")
async def haha(message: Message):
    for _ in range(5):
        await message.answer("🤣🤣🤣")
        await asyncio.sleep(0.5)

# --- ТЕКСТ ---
@dp.message(F.text.lower() == ".bold")
async def make_bold(message: Message):
    if not message.reply_to_message or not message.reply_to_message.text:
        return await message.reply("Ответь на текст.")
    await message.reply(f"**{message.reply_to_message.text}**", parse_mode="Markdown")

@dp.message(F.text.lower() == ".italic")
async def make_italic(message: Message):
    if not message.reply_to_message or not message.reply_to_message.text:
        return await message.reply("Ответь на текст.")
    await message.reply(f"_{message.reply_to_message.text}_", parse_mode="Markdown")

@dp.message(F.text.lower() == ".mono")
async def make_mono(message: Message):
    if not message.reply_to_message or not message.reply_to_message.text:
        return await message.reply("Ответь на текст.")
    await message.reply(f"```{message.reply_to_message.text}```", parse_mode="Markdown")

@dp.message(F.text.lower() == ".crossed")
async def make_crossed(message: Message):
    if not message.reply_to_message or not message.reply_to_message.text:
        return await message.reply("Ответь на текст.")
    await message.reply(f"~~{message.reply_to_message.text}~~", parse_mode="Markdown")

# --- УТИЛИТЫ ---
@dp.message(F.text.lower().startswith(".info"))
async def info(message: Message):
    if not message.reply_to_message:
        return await message.reply("Ответь на сообщение пользователя.")
    user = message.reply_to_message.from_user
    text = (
        f"👤 **Инфо:**\n"
        f"Имя: {user.first_name}\n"
        f"ID: `{user.id}`\n"
        f"Юзернейм: @{user.username if user.username else 'Нет'}\n"
        f"Бот? {'Да' if user.is_bot else 'Нет'}"
    )
    await message.reply(text)

@dp.message(F.text.lower().startswith(".qr "))
async def qr_code(message: Message):
    text_to_qr = message.text[4:]
    img = qrcode.make(text_to_qr)
    bio = io.BytesIO()
    img.save(bio, "PNG")
    bio.seek(0)
    await message.reply_photo(BufferedInputFile(bio.read(), filename="qr.png"))

@dp.message(F.text.lower() == ".meme")
async def meme(message: Message):
    async with aiohttp.ClientSession() as session:
        async with session.get('https://meme-api.com/gimme') as resp:
            data = await resp.json()
            await message.reply_photo(data['url'], caption=data['title'])

@dp.message(F.text.lower().startswith(".type "))
async def type_text(message: Message):
    text = message.text[6:]
    msg = await message.reply("⏳")
    current_text = ""
    for char in text:
        current_text += char
        try:
            await msg.edit_text(current_text)
            await asyncio.sleep(0.1)
        except:
            pass

# --- ЗАПУСК ---
async def main():
    print("БОТ-КОМБАЙН ЗАПУЩЕН!")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())