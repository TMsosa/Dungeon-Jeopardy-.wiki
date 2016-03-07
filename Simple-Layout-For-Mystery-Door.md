`print ("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~")  `

`print ("Welcome to the Mystery Door!")  `

`print ("~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~")  `


`lifeBar = 3  `


`state = 0  `


`def checkLife():  `

    global lifeBar  

    global state   

    print("Your current life is: " + str(lifeBar))  

    if(lifeBar == 0):  

        state = 0  

 `  while(True): `

    if(state == 0):  

        print("You awaken in a room filled with mystery. Which way will you go?")  

        command = input("Front or Back: ")  

        if(command == "Front"):  

            print("you are going towards Mystery Door")  

            state = 1  

        elif(command == "Back"):  

            print("you are running away?")  

            state = 2  

        else:  

            print("Wrong input")  

            state = 0  

    if(state == 1):  

        print("You are in front of the Mystery Door. Will you open it?")  

        command = input("Open or Close: ")  

        if(command == "Open"):  

            print("Oh boy...mystery")  

            state = 0  

        elif(command == "Close"):  

            print("Come on man.....")  

            state = 2  

        else:  

            print("Wrong input")  

            state = 1  

    if(state == 2):  

            print("Well you lost. You can't run away from the Mystery Door HAHAHA")  

            print("THE END?: ")  

            command = input("Y/N: ")  

            if(command =="N"):  

                state = 0  

            else:  

                break

         