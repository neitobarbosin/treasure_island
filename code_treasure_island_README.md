# treasure_island
#find the treasure at the island and win

print(r'''
*******************************************************************************
          |                   |                  |                     |
 _________|________________.=""_;=.______________|_____________________|_______
|                   |  ,-"_,=""     `"=.|                  |
|___________________|__"=._o`"-._        `"=.______________|___________________
          |                `"=._o`"=._      _`"=._                     |
 _________|_____________________:=._o "=._."_.-="'"=.__________________|_______
|                   |    __.--" , ; `"=._o." ,-"""-._ ".   |
|___________________|_._"  ,. .` ` `` ,  `"-._"-._   ". '__|___________________
          |           |o`"=._` , "` `; .". ,  "-._"-._; ;              |
 _________|___________| ;`-.o`"=._; ." ` '`."\ ` . "-._ /_______________|_______
|                   | |o ;    `"-.o`"=._``  '` " ,__.--o;   |
|___________________|_| ;     (#) `-.o `"=.`_.--"_o.-; ;___|___________________
____/______/______/___|o;._    "      `".o|o_.--"    ;o;____/______/______/____
/______/______/______/_"=._o--._        ; | ;        ; ;/______/______/______/_
____/______/______/______/__"=._o--._   ;o|o;     _._;o;____/______/______/____
/______/______/______/______/____"=._o._; | ;_.--"o.--"_/______/______/______/_
____/______/______/______/______/_____"=.o|o_.--""___/______/______/______/____
/______/______/______/______/______/______/______/______/______/______/_____ /
*******************************************************************************
''')
while True:
    print("Welcome to Treasure Island.")
    print("Your mission is to find the treasure.")
    input("Press enter to continue...\n")

    option1= input("You're at a cross road. Where do you want to go? "
                   "Type 'left' or 'right' \n").lower()

    if option1 == "l" or option1 == "left":
        print("You've come to a lake. "
                  "There is an island in the middle of the lake.")

        option2 = input("Type 'wait' to wait for a boat. "
                                 "Type 'swim' to swim across.\n").lower()
        if option2 == "s" or option2 == "swim":
            print("You get attacked by an angry trout. Game Over")
        elif option2 == "w" or option2 == "wait":
            print("You arrive at the island unharmed. There is a house with 3 doors.")

            doors = input("One red, one yellow and one blue. Which colour do you choose?").lower()
            if doors == "red":
                print("It's a room full of fire. Game Over.")
            elif doors == "yellow":
                print("You found the treasure! You Win!")
            elif doors == "blue":
                print("You enter a room of beasts. Game Over.")
            else:
                print("you chose a door that doesn't exist. Game Over")

    else:
            print("Fall into a hole. Game Over. Try it again.")

    play_again = input("\nDo you want to play again? Type 'yes' or 'no': ").lower()
    if play_again != "yes" and play_again != "y":
        print("\nThank you for playing Treasure Island! Goodbye.")
        break  # Rompe el bucle while y termina el programa
