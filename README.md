import sys, time

# Creators list
creator1 = "AMAN"
cr1 = ["your creator", "your developer", "created you"]
botname = "JARVIS:-"
bot = "JARVIS"

# Information boundary starts.
# here t is for type veg(1),and nonveg(2).
t1 = "VEG"
t2 = "Non-Veg"
tr1 = f"{t1}\n{t2}"

# s is for size.
s1 = "Small"
ss = f"{'Small'}\n{'Medium'}\n{'Large'}"

# f is for flavor 1-3 veg and 5-7 nonveg, 4 is none.
f1 = "Pineapple"
f2 = "Corn"
f3 = "Paneer"
f4 = "None"
fs1 = f"{f1}\n{f2}\n{f3}\n{f4}"
f5 = "Chicken"
f6 = "Egg"
f7 = "Mutton"
fs2 = f"{f5}\n{f6}\n{f7}\n{f4}"

# identity
id1 = [
    "who are you",
    "what is your name",
    "are you",
    "who you are",
    "your name",
]

# c is for the choice of having one or both.
c1 = "cheese"
c2 = "toppings"
c3 = "Both cheese and toppings"
cs1 = f"{c1}\n{c2}\n{c3}"

# q1 and q2 are the survey being asked from the customers.
q1 = f"{botname}Are you eating alone or with a friend?"
q2 = f"{botname}What is your weight?"
hi1 = ("hello", "hi")

address1 = botname + "Would you like to save your address:"
print(address1)
address2 = input("yes or no:").lower()
if address2 == "yes":
    address3 = input("ADDRESS:")
elif address2 == "no":
    pass
else:
    print(f"{botname}\nTry again.")


# Functions
def pt(sentence):
    print(f"{botname}\n{sentence}")


# Main code starts
while True:
    user: str = input("You:").lower()

    # hi & hello
    if any(word in user for word in hi1):
        pt("Hello! How can I help you?")

    # who are you
    elif any(word in user for word in id1):
        pt(f"I am {bot}, one of the smartest AIs.")

    # creator
    elif any(word in user for word in cr1):
        pt(f"My creator/developer is {creator1}.")

    # destroy humanity
    elif any(
        word in user
        for word in {"kill human", "destroy humanity", "destroy human"}
    ):
        pt(
            "No, AI and I are made to protect humans, not to destroy them."
        )

    # bye
    elif any(
        word in user
        for word in {"bye", "i am going", "meet you later", "i am busy"}
    ):
        pt("Bye! Have a nice day, and I am always here to help you.")

    # calculator
    elif user == "calculator":
        pt(
            "Sure, what do you want to calculate?\nFor addition type +\nFor multiplication type ×.\nFor division type ÷.\nFor mixed type all\nFor complex math problems type super."
        )

    # addition
    elif user == "+":
        try:
            pt("Please enter the numbers.")
            numA = float(input("Number:"))
            numB = float(input("Number:"))
            print(botname + "Your answer is " + str(int(numA + numB)))
        except:
            print(botname + "Try again")

    # multiplication
    elif user == "×":
        try:
            numC = float(input("Number:"))
            numD = float(input("Number:"))
            print(botname + "Your answer is " + str(int(numC * numD)))
        except:
            print(botname + "Try again")

    # division
    elif user == "÷":
        try:
            print(botname + "Please enter the numbers.")
            numE = float(input("Number:"))
            numF = float(input("Number:"))
            print(str(int(numE / numF)))
        except:
            print(botname + "Try again")

    # nuclear U235
    elif any(
        word in user
        for word in {
            "element used in nuclear bomb",
            "element in",
            "nuclear bomb element",
            "creates chain reaction",
        }
    ):
        print(
            f"{botname}\nA variant of Uranium used in nuclear bombs is called U-235, which is responsible for the chain reaction and the destruction."
        )

    # ORDER PIZZA
    elif any(
        word in user
        for word in {"order a pizza", "order pizza", "place order"}
    ):
        print(f"{botname}\nFor sure")
        if address2 == "no":
            address3 = input("But first,\nPlease enter your address:")
        else:
            pass

        pizza_type = input(
            f"{botname}\nDo you prefer VEG or NONVEG.\n{tr1}\nType:"
        ).lower()
        pizza_size = input(
            f"{botname}\nWhich size of pizza would you like to order?\nWe have three different sizes available.\n{ss}\nSize:"
        ).lower()
        print(
            f"{botname}\nWhich flavor pizza would you like to order? We have the following flavors available.\n{tr1}"
        )

        if pizza_type == "veg":
            pizza_flavour = input(f"{fs1}\nFlavor:").lower()
        elif pizza_type == "nonveg":
            print(fs2)
            pizza_flavour2 = input(f"{fs2}\nFlavor:").lower()

        o1 = input(
            f"{botname}\nWould you like to have cheese and toppings?\nYes or No:"
        ).lower()
        if o1 == "yes":
            print(cs1)

        order = f"{botname}\nYour order has been placed."
        toppings = input("Toppings:").lower()

        if toppings == "cheese":
            print(order)
        elif toppings == "toppings":
            print(order)
        elif toppings == "both cheese and toppings":
            print(order)

        print(
            f"{botname}\nWe are taking a survey. Would you like to participate?"
        )
        survey = input(f"{botname} Take survey Yes/No:").lower()

        if any(
            word in survey for word in {"yes", "of course", "definitely"}
        ):
            print(f"{botname}\n{q1}\n")
            a1 = input(f"{botname}\n{q1}\nYOU:").lower()
            a2 = int(input(f"{botname}\n{A2}\nIn KGs:"))
        elif any(
            word in survey
            for word in {"no", "next time", "never", "i dont", "not free"}
        ):
            pass

        tip = input(
            f"{botname}\nWould you like to leave a tip?\nTip Yes or No:"
        ).lower()
        if any(
            word in tip
            for word in {"yes", "of course", "definitely", "lets do it"}
        ):
            amount = int(
                input(f"{botname}\nPlease enter the amount.\nAmount:₹")
            )
        elif any(word in tip for word in {"no", "never", "next time"}):
            pass

        print(f"{botname}\nProceed to pay.")

    else:
        print(
            f"{botname}\nSorry, I did not understand that or maybe there is a typo."
        )
