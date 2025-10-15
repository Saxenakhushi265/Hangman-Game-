# Hangman-Game-
Hangman is a classic word- guessing game built in Python, where players try to uncover a hidden word by guessing letters within limited chances. It blends logic, vocabulary and fun showcasing Python's simplicity and creativity in game development.
import random 
import game_stages
word_list=("hello","calendar","aeroplane","fruits","vegetables","phone","birthday","celebration","apple","mango","moon","beautiful","computer","calculator")
lives=6
choosen_word=random.choice(word_list)
print(choosen_word)
display=[]
for letter in range(len(choosen_word)):
    display+="_"
print (display)
game_over=False
while not game_over:
    guessed_letter=input("GUESS A LETTER:").lower()
    for position in range(len(choosen_word)):
        letter=choosen_word[position]
        if letter==guessed_letter:
            display [position]= guessed_letter
    print(display)
    if guessed_letter not in choosen_word:
       lives -=1
       if lives ==0:
            game_over =True
            print("YOU LOSE!!!")
    if"_" not in display:
        game_over=True
        print("YOU WIN!!!")         
    print(game_stages.stages[lives])
