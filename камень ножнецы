print("ИГРА 'камень, ножницы, бумага'")
import random

def main():
    while True:
        print("1 --> камень")
        print("2 --> ножницы")
        print("3 --> бумага")
        try:
            w = int(input("выберите ход:"))
            if w == 1:
                e = random.randint(4,5)
                if e == 4:
                    print("это был ножницы, ты выиграл")
                elif e == 5:
                    print("это была бумага, ты проиграл")
            elif w == 2:
                r = random.randint(6,7)
                if r == 6:
                    print("это был камень, ты проиграл")
                elif r == 7:
                    print("это была бумага, ты выиграл")
            elif w == 3:
                t = random.randint(8,9)
                if t == 8:
                    print("это был камень, ты выиграл")
                elif t == 9:
                    print("это были ножнецы, ты проиграл")

        except:
            print("что то не так")
main()