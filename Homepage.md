import time
import random

print("🧠 Welcome to the Stupid AI Mind Reader!")
print("Think of a number between 1 and 10. Don't tell me!")
input("Press Enter when you're ready...")

print("\nReading your mind...")
time.sleep(2)

random_thought = random.choice([
    "You were thinking about pizza. 🍕",
    "Your brain is buffering... please upgrade RAM. 🤯",
    "Hmm... is it 42? Wait, wrong universe. 🌌",
    "You were thinking about skipping this game. Rude. 😒",
    "Definitely 7. No wait... cat videos. 🐱",
    "I sense confusion. That's normal. 😵",
    "Your number is... triangle? Yeah, math isn't my strong suit. 🔺",
])

print(f"\n🤖 AI says: {random_thought}")

input("\nPress Enter to exit before I embarrass myself more... 😅")
enjoy the game