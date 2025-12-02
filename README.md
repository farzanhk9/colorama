import time
from colorama import init, Fore, Back, Style

# Initialize colorama
init(autoreset=True)

# Function to create a fancy ASCII art with colors
def fancy_text_art():
    art = [
        "  _______        _______  _______  _______    ",
        " /  _____|      |  _____||  _____||  _____|   ",
        "|  |  __       |  |__   |  |__   |  |__      ",
        "|  | |_ |      |  _____| |  _____||  _____|    ",
        "|  |__| |      |  |__   |  |__   |  |__       ",
        " \\______|      |______| |______| |______|     "
    ]
    
    # Loop through each line and print it with a fancy color
    for line in art:
        print(Fore.CYAN + Back.MAGENTA + Style.BRIGHT + line)
        time.sleep(0.3)  # Delay to create a fancy effect

    print(Fore.YELLOW + Back.BLACK + Style.BRIGHT + "Welcome to the Fancy Terminal Art!")

# Call the function to display the art
fancy_text_art()

