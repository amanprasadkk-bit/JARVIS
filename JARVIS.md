#last going edit line none
# full code updated
import sys, time
 #type_print(text):

#Creators list
creator1='AMAN'
cr1=['your creator','your devloper','created you']
botname='JARVIS:-'
bot='JARVIS'
#Informatioj boundry starts.
# here t is for type veg(1),and nonveg(2).
t1='VEG'
t2='Non-Veg'
tr1=f"{t1}\n{t2}"
#s is for size.
s1='Small'
ss=f"{'Small'}\n{'Medium'}\n{'Large'}"
#f is for flavour 1-3veg and 5-7 nonveg 4 is none.
f1='Pineapple'
f2='Corn'
f3='Paneer'
f4='None'
fs1=f"{f1}\n{f2}\n{f3}\n{f4}"
f5='Chicken'
f6='Egg'
f7='Mutton'
fs2=f"{f5}\n{f6}\n{f7}\n{f4}"
#identity
id1=['who are you','what is your name','are you','who you are','your name']
# c is for the choice of having one or both.
c1='cheeze'
c2='topings'
c3='Both cheeze and topings'
cs1=f"{c1}\n{c2}\n{c3}"
#q1 and q2 are the survey being asked from the costumers.
q1=f"{botname}Are you eating alone or with friend?"
q2=f"{botname}what is your weight?"
hi1=('hello','hi')
adress1=(botname+'Would you like to save your adress:')
print(adress1)
adress2=input('yes or no:').lower()
if adress2=='yes':
    adress3=input('ADRESS:')
elif adress2=='no':
        pass
else:
    print(f"{botname}\nTry again.")
#while adress2 != 'yes' or 'no' or 'maybe':
   # adress2=input('yes or no:').lower()
#Functions
def pt(sentence):
    print(f"{botname}\n{sentence}")
#Information boundry ends.


#Main code starts
while True:
    user: str=input('You:').lower()
#hi & hello
    if any(word in user for word in hi1):
        pt(f"Hello, How can i help you.")
# who are you
    elif any(word in user for word in id1):
       pt(f"I am {bot} one of the smartest AI.")
# creator
    elif any(word in user for word in cr1):
        pt(f"My creator/devloper is {creator1}.")
# destroy humanity
    elif any(word in user for word in{'kill human','destroy humanity','destroy human'}):
        pt(f"No i and other Ai's are made to protect humans not to destroy them.")
#bye 
    elif any(word in user for word in {'bye','am going','meet you later','an busy'}):
        pt(f"Bye,Have a nice day,and I am always here to help you.")
# calculator
    elif user=='calculator':
        pt(f"sure what you want to calculate.\nFor addition type +\nFor multipication type ×.\nFor division type ÷.\nFor mixed type all\nFor complex math's problem type super.")
# addition
    elif user=='+':
        try:
            pt('Please enter the number')
            numA=(float(input('Number:')))
            numB=(float(input('Number:')))
            print(botname+'Your answer is '+str(int(numA+numB)))
        except:
            print(botname+'Try again')
#multiplication
    elif user=='×':
        try:
            numC=(float(input('Number:')))
            numD=(float(input('number:')))
            print(botname+'your answer is '+str(int(numC*numD)))
        except:
            print(botname+'Try again')
# division
    elif user=='÷':
        try:
            print(botname+'plese enter the number')
            numE=(float(input('Number:')))
            numF=(float(input('Number:')))
            print(str(int(numE/numF)))
        except:
            print(botname+'Try again')
#SUPER 
    #elif user
# nuclerar U235
    elif any(word in user for word in{'element used in nucler boom','element in','nuclear boom element','creates chain reaction',}):
       print(f"{botname}\nA varient of Uranium is use in nuclear boom called U235 and it is responsible for the chain reaction, and the destruction.")
# BIG DEAL
#    ORDER PIZZA   
    elif any(word in user for word in{'order a pizza','order pizza','place order'}):
        print(f"{botname}\nFor sure")
        if adress2=='no':
            adress3=input('But first,\nPlease enter your adress:')
        else:
            pass
        pizza_type=input(f"{botname}\nDo you prefer VEG or NONVEG.\n{tr1}\nType:").lower()
        pizza_size=input(f"{botname}\nwhich size of pizza would you like to order,\nWe have three differen sizes avilable.\n{ss}\nSize:").lower()
        print(f"{botname}\nWhich flavour pizza would you like to order we have the following flavours avilable.\n{tr1}")
        if pizza_type=='veg':
            pizza_flavour=input(f"{fs1}\nFlavour:").lower()
        elif pizza_type=='nonveg':
            print(fs2)
            pizza_flavour2=input(f"{fs2}\nFlavour:").lower()
        o1=input(f"{botname}\nWould you like to have cheeze and topings.\nYes or No:").lower()
        if o1=='yes':
            print(cs1)
        order=f"{botname}'\nYour order has been placed."
        topings=input('Topings:').lower()
        if topings=='cheeze':
                    print(order)
        elif topings=='topings':
            print(order)
        elif topings=='both cheeze and topings':
            print(order)
        print(f"{botname}\nWe are having a survey would you like to give the survey.")
        survey=input(f"{botname} Give survey Yes/No:").lower()
        if any(word in survey for word in {'yes','of course','definetely'}):
            print(f"{botname}\n{q1}\n")
            a1=input(f"{botname}\n{q1}\nYOU:").lower()
            a2=int(input(f"{botname}\nIn KG's:"))
        elif any(word in survey for word in {'no','next time','never','i dont','not free'}):
            pass
        tip=input(f"{botname}\nWould you like to give a tip.\nTip Yes or No:").lower()
        if any(word in tip for word in {'yes','of curse','defilently','lets do it'}):
            amount=int(input(f"{botname}\nPlease enter the amount.\nAmount:₹"))
        elif any(word in tip for word in {'no','never','next time'}):
            pass
        print(f"{botname}\nProceed to pay.")
        #working on soon 
    else:
       print(f"{botname}\nSorry i did not understand that or maybe there is a typo or missprint.")
       