# Importing required modules
import customtkinter as ctk
import tkinter as tk
from PIL import ImageTk,Image
from tkinter import messagebox
from datetime import datetime
import time
import random
import sqlite3

# Create a connection to the SQLite database
conn = sqlite3.connect('foodtruck.db')
cur = conn.cursor()
cur.execute('CREATE TABLE IF NOT EXISTS staff(Member_ID AUTO_INCREMENT, Member_Name TEXT,Member_Surname TEXT ,Member_Password TEXT,Member_IDNO TEXT,Member_Cellphone TEXT,Member_Username TEXT)')
cur.execute('CREATE TABLE  IF NOT EXISTS Item_Prices(Item TEXT,R REAL)')
cur.execute('CREATE TABLE IF NOT EXISTS orders  (order_number INTEGER,Burgers TEXT,Toppings TEXT,Sides TEXT,Drink TEXT,Total REAL,Date DATETIME)')
conn.commit()

#creating the windows for each function
class MainApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Main Window")
        self.geometry("1000x1000")
        # image for the welcome page
        img1=ImageTk.PhotoImage(Image.open('foodtruck.png'),size='large')

        l1 = ctk.CTkLabel(master=self,text='', image=img1, width=320, height=360, anchor='center',compound='center',)
        l1.place(x=0, y=0, relwidth=1, relheight=1)
        message=ctk.CTkLabel(self,text='Welcome to Bite on Wheels!',text_color='red',font=('Times', 38), width=40, height=10)
        message.pack(side='top',pady=0.5)
        #will open the staff log-in page
        staff_button=ctk.CTkButton(self,text='Staff member',text_color='white',fg_color='black',hover_color='orange',command=self.open_window1)
        staff_button.pack(side='left',pady=2)
        staff_button.place(x=150, y=400)
        #will open the customer order page
        customer_button=ctk.CTkButton(self,text='Customer',text_color='White',fg_color='black',hover_color='orange',command=self.open_window2)
        customer_button.pack(side='right',pady=2)
        customer_button.place(x=405, y=400)
        

    def open_window1(self):
        window1 = Window1(self)
        window1.grab_set()


    def open_window2(self):
        window2 = Window2 (self)
        window2.grab_set()
        Window1.destroy
        
    def open_window3(self):
        window3 = Window3(self)
        window3.grab_set()
        Window2.destroy
    def open_window4(self):
        window4 = window4(self)
        window4.grab_set()
        Window3.destroy
    def open_window5(self):
        window5 = window5(self)
        window5.grab_set()
        Window4.destroy
    def open_window6(self):
        window6 = window6(self)
        window6.grab_set()
        Window5.destroy

class Window1(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 1")
        self.geometry("1000x1000")
       
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')
        l1 = ctk.CTkLabel(self,text='', image=img1, width=320, height=360, anchor='center',compound='center')
        l1.place(x=0, y=0, relwidth=1, relheight=1)
        Main_frame=ctk.CTkFrame(self,width=800,height=500)
        Main_frame.pack(expand=True)
        #Log-in frame
        frame1=ctk.CTkFrame(Main_frame,width=300,height=200)
        frame1.grid(row=0, column=0, padx=10, pady=10)
        #frame1.pack(side='left',padx=10,expand=True)
        username_label = ctk.CTkLabel(frame1, text='Username',  text_color='white', font=('Times', 14), width=60, height=15)#,image=img1)
        username_label.pack(padx=0.5,pady=0.5,expand=1)

        username_entry = ctk.CTkEntry(frame1, width=60, height=30)#,image=img1)
        username_entry.pack(pady=(0, 0.5))

        password_label = ctk.CTkLabel(frame1, text='Password', text_color='white', font=('Times', 14), width=60, height=15)#,image=img1)
        password_label.pack(padx=0.5, pady=(0, 0.5))
        password_entry=ctk.CTkEntry(frame1,show='*',width=60,height=30)

        password_entry.pack(pady=(0, 0.5))

        #sign up frame
        frame2=ctk.CTkFrame(Main_frame,width=400,height=800)
        frame2.grid(row=0, column=1, padx=10, pady=10)
        #frame2.pack(side='right',padx=5,expand=1)
        Member_Name=ctk.CTkLabel(frame2,text='Enter your name:',text_color='white',font=('Times',14))
        Member_Name.pack(padx=0.5,pady=0.5)
        Name=ctk.CTkEntry(frame2,width=60,height=17)
        Name.pack(pady=(0, 0.5))

        Member_Surname=ctk.CTkLabel(frame2,text='Enter your surname:',text_color='white',font=('Times',14))
        Member_Surname.pack(padx=0.5,pady=0.5)
        Surname=ctk.CTkEntry(frame2,width=60,height=15)
        Surname.pack(pady=(0,0.5))

        Member_IDNO=ctk.CTkLabel(frame2,text='Enter your ID number:',text_color='white',font=('Times',14))
        Member_IDNO.pack(padx=0.5,pady=0.5)
        IDNO=ctk.CTkEntry(frame2,width=60,height=15)
        IDNO.pack(pady=(0, 0.5))

        Member_Username=ctk.CTkLabel(frame2,text='Enter your username:',text_color='white',font=('Times',14))
        Member_Username.pack(padx=0.5,pady=0.5)
        Username=ctk.CTkEntry(frame2,width=60,height=15)
        Username.pack(pady=(0, 0.5))

        Member_Cellphone=ctk.CTkLabel(frame2,text='Enter your cellphone number:',text_color='white',font=('Times',14))
        Member_Cellphone.pack(padx=0.5,pady=0.5)
        Cellphone=ctk.CTkEntry(frame2,width=60,height=15)
        Cellphone.pack(pady=(0, 0.5))

        Member_Password=ctk.CTkLabel(frame2,text='Enter Your password',text_color='white',font=('Times',14))
        Member_Password.pack(padx=0.5,pady=0.5)
        password=ctk.CTkEntry(frame2,width=60,show='*',height=15)
        password.pack(pady=(0, 0.5))
        Member_Password2=ctk.CTkLabel(frame2,text='Re-enter Your password',text_color='white',font=('Times',14))
        Member_Password2.pack(padx=0.5,pady=0.5)
        password2=ctk.CTkEntry(frame2,width=60,show='*',height=15)
        password2.pack(pady=(0, 0.5))

        #Sign-UP function
        def sign_up():
            name = Name.get()
            surname = Surname.get()
            id=IDNO.get()
            username=Username.get()
            cellphone=Cellphone.get()
            password1=password.get()
            password_2=password2.get()
            if password1!= password_2:
                messagebox.showerror('Error', 'Passwords do not match')
                return
            if len(id)<13:
                messagebox.showerror('Error','ID Number is too short !')
                return
            if len(cellphone)<10:
                messagebox.showerror('Error','Cellphone Number is too short!')
                return
            #Add user to database
            cur.execute('INSERT INTO staff(Member_Name, Member_Surname, Member_Password, Member_IDNO, Member_Cellphone, Member_Username) VALUES (?,?,?,?,?,?)', (name, surname, password1, id, cellphone, username))
            conn.commit()
            messagebox.showinfo('Result','Sign-Up successful!')
               



        #log_infunction
        def log_in():
            username = username_entry.get()
            password = password_entry.get()
            cur.execute('SELECT * FROM staff WHERE Member_Username = ? AND Member_Password =? ', (username, password))
            result=cur.fetchmany()
            self.open_window3()
            if result[0]=='':
                messagebox.showerror('Error', 'Incorrect username or password')
                return
            else:
                 messagebox.showinfo('Result',f'Here is the result{result}')
                 return
            
        button = ctk.CTkButton(frame1, text='Login', fg_color="red", command=log_in)
        button.pack(padx=0.5, pady=0.5)

        button2=ctk.CTkButton(frame2,text='Sign-UP',fg_color='blue',command= sign_up)
        button2.pack(padx=0.5,pady=0.5)

        self.grid_columnconfigure(0, weight=1)
        self.grid_columnconfigure(1, weight=1)
        self.grid_rowconfigure(0, weight=1)
    def open_window3(self):
        window3 = Window3(self)
        window3.grab_set()
    def open_window4(self):
        window4 = window4(self)
        window4.grab_set()
    def open_window5(self):
        window5 = window5(self)
        window5.grab_set()
    def open_window6(self):
        window6 = window6(self)
        window6.grab_set()
    def open_window7(self):
        window7 = window7(self)
        window7.grab_set()
        

class Window2(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 2")
        
        self.geometry("1000x1000")
        img1=ImageTk.PhotoImage(Image.open('LOG-IN.jpg'),size='large')
        l1 = ctk.CTkLabel(self, image=img1, width=320, height=360, anchor='center',compound='center')
        label=ctk.CTkLabel(self, text='Place your order!'+time.strftime('%H:%M:%S'), text_color='Red', font=('Times', 20), anchor='center')
        label.pack(pady=10)
        label.after(1000,)
        #top&bottom frames
        top_frame=ctk.CTkFrame(self,fg_color='dark gray')
        top_frame.pack(side='top',fill='both',expand=True)
        bottom_frame=ctk.CTkFrame(self,fg_color='dark gray')
        bottom_frame.pack(side='top',fill='both',expand=True)
         #burger frame
        burger_frame=ctk.CTkFrame(top_frame)
        burger_frame.pack(side='left',fill='both',expand=True)
        def display_option():
            
            if radio_var.get()=='other':
                display_label.configure(text='Please make a selection!')
            elif radio_var.get()=='Cheese Burger':
                display_label.configure(text='You have selected a cheese burger')
                                
            elif radio_var.get()=='Beef Burger':
                display_label.configure(text='You have selected a beef burger')
                
            else:
                display_label.configure(text='You have selected a chicken burger')
                
            

        
        burger_label=ctk.CTkLabel(burger_frame,text='Choose the burger you want')
        burger_label.pack(pady=10)
        radio_var= ctk.StringVar(value='other')
        burger_one=ctk.CTkRadioButton(burger_frame,text='Cheese R54,90',value='Cheese Burger',variable=radio_var)
        burger_one.pack(pady=5)
        burger_two=ctk.CTkRadioButton(burger_frame,text='Beef R54,90',value='Beef Burger',variable=radio_var)
        burger_two.pack(pady=5)
        burger_three=ctk.CTkRadioButton(burger_frame,text='Chicken R59,90',value='Chicken Burger',variable=radio_var)
        burger_three.pack(pady=5)
        display_label=ctk.CTkLabel(burger_frame,text='',font=('Times',15))
        display_label.pack(pady=10)
        burger_button=ctk.CTkButton(burger_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=display_option)
        burger_button.pack(pady=10)

        #Toppings frames
        toppings_frame=ctk.CTkFrame(top_frame)
        toppings_frame.pack(side='right',fill='both',expand=True)
        def toppings_options():
            
            if topping_var.get()=='other':
                topping_label.configure(text='Please make a selection!')
            elif topping_var.get()=='Bacon':
                topping_label.configure(text='You have selected a Bacon topping')
                
            elif topping_var.get()=='Jalapeno':
                topping_label.configure(text='You have selected a Jalapeno topping')
                
            else:
                topping_label.configure(text='You have selected an Avocado topping')
                
            

        
        topping_label=ctk.CTkLabel(toppings_frame,text='Choose the extra topping you want')
        topping_label.pack(pady=10)
        topping_var= ctk.StringVar(value='other')
        topping_one=ctk.CTkRadioButton(toppings_frame,text='Bacon R10',value='Bacon',variable=topping_var)
        topping_one.pack(pady=5)
        topping_two=ctk.CTkRadioButton(toppings_frame,text='Jalapeno R5',value='Jalapeno',variable=topping_var)
        topping_two.pack(pady=5)
        topping_three=ctk.CTkRadioButton(toppings_frame,text='Avacado R15',value='Avacado',variable=topping_var)
        topping_three.pack(pady=5)
        topping_label=ctk.CTkLabel(toppings_frame,text='',font=('Times',15))
        topping_label.pack(pady=10)
        topping_button=ctk.CTkButton(toppings_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=toppings_options)
        topping_button.pack(pady=10)

        #Sides frames
        side_frame=ctk.CTkFrame(bottom_frame)
        side_frame.pack(side='right',fill='both',expand=True)
        def side_option():
            
            if side_var.get()=='other':
                sides_label.configure(text='Please make a selection!')
            elif side_var.get()=='Fries':
                sides_label.configure(text='You have selected fries')
                
            elif side_var.get()=='Onion rings':
                sides_label.configure(text='You have selected onion rings')
                
            elif side_var.get()=='Salad' :
                sides_label.configure(text='You have selected a salad')
                
            else:
                sides_label.configure(text='You have selected cheese balls')

            

        
        Top_label=ctk.CTkLabel(side_frame,text='Choose the Side you want')
        Top_label.pack(pady=10)
        side_var= ctk.StringVar(value='other')
        side_one=ctk.CTkRadioButton(side_frame,text='Fries R24,90',value='Fries',variable=side_var,)
        side_one.pack(pady=5)
        side_two=ctk.CTkRadioButton(side_frame,text='Onion rings R24,90',value='Onion rings',variable=side_var)
        side_two.pack(pady=5)
        side_three=ctk.CTkRadioButton(side_frame,text='Salad 29,90',value='Salad',variable=side_var)
        side_three.pack(pady=5)
        side_four=ctk.CTkRadioButton(side_frame,text='Cheese balls R35,20',value='Cheese balls',variable=side_var)
        side_four.pack(pady=5)
        sides_label=ctk.CTkLabel(side_frame,text='',font=('Times',15))
        sides_label.pack(pady=10)
        side_button=ctk.CTkButton(side_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=side_option)
        side_button.pack(pady=10)

        #Drinks frame
        drink_frame=ctk.CTkFrame(bottom_frame)
        drink_frame.pack(side='left',fill='both',expand=True)
        def drink_option():
            
            if drink_var.get()=='other':
                drink_label.configure(text='Please make a selection!')
            elif drink_var.get()=='Coke':
                drink_label.configure(text='You have selected Coke')
                
            elif drink_var.get()=='Sprite':
                drink_label.configure(text='You have selected Sprite')
                
            elif drink_var.get()=='Fanta' :
                drink_label.configure(text='You have selected Fanta')
                
            else:
                drink_label.configure(text='You have selected Water')
                
            

        
        Main_label=ctk.CTkLabel(drink_frame,text='Choose the drink you want')
        Main_label.pack(pady=10)
        drink_var= ctk.StringVar(value='other')
        drink_one=ctk.CTkRadioButton(drink_frame,text='Coke R10',value='Coke',variable=drink_var)
        drink_one.pack(pady=5)
        drink_two=ctk.CTkRadioButton(drink_frame,text='Sprite R10',value='Sprite',variable=drink_var)
        drink_two.pack(pady=5)
        drink_three=ctk.CTkRadioButton(drink_frame,text='Fanta R10',value='Fanta',variable=drink_var)
        drink_three.pack(pady=5)
        drink_four=ctk.CTkRadioButton(drink_frame,text='Water R8',value='Water',variable=drink_var)
        drink_four.pack(pady=5)
        drink_label=ctk.CTkLabel(drink_frame,text='',font=('Times',15))
        drink_label.pack(pady=10)
        drink_button=ctk.CTkButton(drink_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=drink_option)
        drink_button.pack(pady=10)





        #Save the order to a texfile
        def save_selection():
            
            user_choice=[]
            current_time = datetime.now().strftime('%m-%d %H:%M:%S')
            burger_choice=radio_var.get()
            topping_choice=topping_var.get()
            side_choice=side_var.get()
            drink_choice=drink_var.get()
            user_choice.append(burger_choice)
            user_choice.append(topping_choice)
            user_choice.append(side_choice)
            user_choice.append(drink_choice)
            print(user_choice)
            order_number =random.randint(1, 100)
            cur.execute("SELECT SUM(R) FROM Item_Prices WHERE Item IN (?,?,?,?)", (user_choice))
            Total_price=cur.fetchone()
            order_file='orders.txt'
            file=open(order_file,'a')
            file.write('Order Number: '+str(order_number)+'\n')
            file.write('Burger: '+burger_choice+'\n')
            file.write('Topping: '+topping_choice+'\n')
            file.write('Side: '+side_choice+'\n')
            file.write('Drink: '+drink_choice+'\n')
            file.write('Total Price: $'+str(Total_price)+'\n')
            file.write('Date:'+current_time+'\n')
            file.write('-----------------------------------------\n')
            file.write('')
            file.close()
            messagebox.showinfo('Order Placed', f'Your Total is{Total_price[0]}')
            messagebox.showinfo('Order Number',f'Your order number is {order_number}')
            # save selection to database
            cur.execute('INSERT INTO orders (order_number, Burgers,Toppings,Sides,Drink,Total,Date) VALUES (?, ?,?,?,?,?,?)',(order_number,burger_choice,topping_choice,side_choice,drink_choice,Total_price[0] ,current_time))
            conn.commit()
            
        #Place order button
        order_button=ctk.CTkButton(side_frame,text='Place order',text_color='White',fg_color='red',hover_color='orange',command=save_selection)
        order_button.pack(pady=10)
        

class Window3(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 3")
        self.geometry("400x400")
         # Image for buy-stock
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')

        l1 = ctk.CTkLabel(master=self,text='', image=img1, width=320, height=360, anchor='center',compound='center')
        l1.place(x=0, y=0, relwidth=1, relheight=1)

        
        #drop box that allows the staff member to select what they want to do
        def optionmenu_callback(choice):
            choice=optionmenu.get()
            print(choice)
            if choice=="Buy stock":
                self.open_window4()
            elif choice=='Sales':
                self.open_window5()
            elif choice == 'Inventory':
                self.open_window6()
            elif choice=='Report':
                 self.open_window7()
            else:
                pass # Do nothing
        
        Choice_label=ctk.CTkLabel(self,text='Select what you want to do:',text_color='red',fg_color='white')  
        Choice_label.pack(pady=20)
        optionmenu = ctk.CTkOptionMenu(self, values=["Buy stock", "Sales", "Inventory",'Report'], command = optionmenu_callback, fg_color='black')
        optionmenu.pack(pady=10)

   
    def open_window3(self):
        window3 = Window3(self)
        window3.grab_set()

    def open_window4(self):
        window4 = Window4(self)
        window4.grab_set()
    def open_window5(self):
        window5 = Window5(self)
        window5.grab_set()
    def open_window6(self):
        window6 = Window6(self)
        window6.grab_set()     
    def open_window7(self):
        window7 = Window7(self)
        window7.grab_set()   
            
class Window4(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 4")
        self.geometry("1000x1000")
        # Image for buy-stock
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')

        l1 = ctk.CTkLabel(master=self,text='', image=img1, width=320, height=360, anchor='center',compound='center',)
        l1.place(x=0, y=0, relwidth=1, relheight=1)
        label=ctk.CTkLabel(self,text='Buy Stock!',text_color='Red',font=('Times',30),fg_color='black')
        label.grid(row=0,column=5,pady=5)
        #Submit function for the buy stock
        def submit():

            price=0
            price=float(price)
            buns = int(tbxBuns.get())
            beef_patty= int(tbxBeef_patty.get())
            chicken_breasts=int(tbxChicken_breasts.get())
            lettuce=int(tbxLettuce.get())
            tomatoes= int(tbxTomatoes.get())
            cheese_slices= int(tbxCheese_slices.get())
            onions= int(tbxOnions.get())
            pickles= int(tbxPickles.get())
            avocados= int(tbxAvocados.get())
            bacon= int(tbxBacon.get())
            jalapenos=int(tbxJalapenos.get())
            ketchup= int(tbxKetchup.get())
            mustard=int(tbxMustard.get())
            mayonnaise=int(tbxMayonnaise.get())
            burger_wrappers=int(tbxBurger_wrappers.get())
            napkins=int(tbxNapkins.get())
            soda_cans=int(tbxSoda_cans.get())
            bottled_water=int(tbxBottled_water.get())
            potatoes=int(tbxPotatoes.get())
            oil=int(tbxOil.get())
            salt=int(tbxSalt.get())
            fry_containers=int(tbxFry_containers.get())
            dish_soap=int(tbxDish_soap.get())

            #Calculate total price
            price=price+ float(buns*2)
            price=price+ float(beef_patty*20)
            price=price+ float(chicken_breasts*15)
            price=price+ float(lettuce*10)
            price=price+ float(tomatoes*5)
            price=price+ float(cheese_slices*2)
            price=price+ float(onions*3)
            price=price+ float(pickles*1)
            price=price+ float(avocados*9)
            price=price+ float(bacon*20)
            price=price+ float(jalapenos*1)
            price=price+ float(ketchup*20)
            price=price+ float(mustard*25)
            price=price+ float(mayonnaise*30)
            price=price+ float(burger_wrappers*0.5)
            price=price+ float(napkins*0.2)
            price=price+ float(soda_cans*13)
            price=price+ float(bottled_water*8)
            price=price+ float(potatoes*38)
            price=price+ float(oil*95)
            price=price+ float(salt*5)
            price=price+ float(fry_containers*2)
            price=price+ float(dish_soap*30)

            #Save order summary
            current_time = datetime.now().strftime('%m-%d %H:%M:%S')
            order_number = random.randint(1, 10000)
            order_file = 'stock_orders.txt'
            file=open(order_file,'a')
            file.write('Order Number: '+ str(order_number)+'\n')
            file.write('Buns: '+str(buns)+' @ R2.00 each'+'\n')
            file.write('Beef patties: '+str(beef_patty)+' @ R20.00 each'+'\n')
            file.write('Chicken breasts: '+str(chicken_breasts)+' @ R15.00 each'+'\n')
            file.write('Lettuce: '+str(lettuce)+' @ R10.00 each'+'\n')
            file.write('Tomatoes: '+str(tomatoes)+' @ R5.00 each'+'\n')
            file.write('Cheese slices: '+str(cheese_slices)+' @ R2.00 each'+'\n')
            file.write('Onions: '+str(onions)+' @ R3.00 each'+'\n')
            file.write('Pickles: '+ str(pickles)+' @ R1.00 each'+'\n')
            file.write('Avocados: '+str(avocados)+' @ R9.00 each'+'\n')
            file.write('Bacon: '+str(bacon)+' @ R20.00 each'+'\n')
            file.write('Jalapenos: '+str(jalapenos)+' @ R1.00 each'+'\n')
            file.write('Ketchup: '+str(ketchup)+' @ R20.00 each'+'\n')
            file.write('Mustard: '+str(mustard)+' @ R25.00 each'+'\n')
            file.write('Mayonnaise: '+str(mayonnaise)+' @ R30.00 each'+'\n')
            file.write('Burger wrappers: '+str(burger_wrappers)+' @ R0.50 each'+'\n')
            file.write('Napkins: '+str(napkins)+' @ R0.20 each'+'\n')
            file.write('Soda cans: '+str(soda_cans)+' @ R13.00 each'+'\n')
            file.write('Bottled water: '+str(bottled_water)+' @ R8.00 each'+'\n')
            file.write('Potatoes: '+str(potatoes)+' @ R38.00 each'+'\n')
            file.write('Oil: '+str(oil)+' @ R95.00 each'+'\n')
            file.write('Salt: '+str(salt)+' @ R5.00 each'+'\n')
            file.write('Fry containers: '+str(fry_containers)+' @ R2.00 each'+'\n')
            file.write('Dish soap: '+str(dish_soap)+' @ R30.00 each'+'\n')
            file.write('Total Amount: R'+ str(price)+'\n')
            file.write('Date: '+str(current_time)+'\n')
            file.write('-----------------------------------------------------------------------\n')
            file.write('')
            file.close()

            #Display order results
            messagebox.showinfo('Order Summary', 'Order Number: '+ str(order_number)+'\nTotal Amount: '+ str(price)+'\nOrder saved to stock_orders.txt')

        def clear_fields():
            #Clear fields
            tbxBuns.delete()
            tbxBeef_patty.delete()
            tbxChicken_breasts.delete()
            tbxAvocados.delete()
            tbxBacon.delete()
            tbxJalapenos.delete()
            tbxLettuce.delete()
            tbxTomatoes.delete()
            tbxCheese_slices.delete()
            tbxOnions.delete()
            tbxPickles.delete()
            tbxKetchup.delete()
            tbxMustard.delete()
            tbxMayonnaise.delete()
            tbxBurger_wrappers.delete()
            tbxNapkins.delete()
            tbxSoda_cans.delete()
            tbxBottled_water.delete()
            tbxPotatoes.delete()
            tbxOil.delete()
            tbxSalt.delete()
            tbxFry_containers.delete()
            tbxDish_soap.delete()


        #Create text boxes
        tbxBuns = ctk.CTkEntry(self, width=100)
        tbxBuns.grid(row=3, column=2)
        tbxBeef_patty=ctk.CTkEntry(self,width=100)
        tbxBeef_patty.grid(row=4,column=2)
        tbxChicken_breasts=ctk.CTkEntry(self,width=100)
        tbxChicken_breasts.grid(row=5,column=2)
        tbxAvocados=ctk.CTkEntry(self,width=100)
        tbxAvocados.grid(row=6,column=2)
        tbxBacon=ctk.CTkEntry(self,width=100)
        tbxBacon.grid(row=7,column=2)
        tbxJalapenos=ctk.CTkEntry(self,width=100)
        tbxJalapenos.grid(row=8,column=2)
        tbxLettuce=ctk.CTkEntry(self,width=100)
        tbxLettuce.grid(row=9,column=2)
        tbxTomatoes=ctk.CTkEntry(self,width=100)
        tbxTomatoes.grid(row=10,column=2)
        tbxCheese_slices=ctk.CTkEntry(self,width=100)
        tbxCheese_slices.grid(row=11,column=2)
        tbxOnions=ctk.CTkEntry(self,width=100)
        tbxOnions.grid(row=12,column=2)
        tbxPickles=ctk.CTkEntry(self,width=100)
        tbxPickles.grid(row=13,column=2)
        tbxKetchup=ctk.CTkEntry(self,width=100)
        tbxKetchup.grid(row=3,column=6)
        tbxMustard=ctk.CTkEntry(self,width=100)
        tbxMustard.grid(row=4,column=6)
        tbxMayonnaise=ctk.CTkEntry(self,width=100)
        tbxMayonnaise.grid(row=5,column=6)
        tbxBurger_wrappers=ctk.CTkEntry(self,width=100)
        tbxBurger_wrappers.grid(row=6,column=6)
        tbxNapkins=ctk.CTkEntry(self,width=100)
        tbxNapkins.grid(row=7,column=6)
        tbxSoda_cans=ctk.CTkEntry(self,width=100)
        tbxSoda_cans.grid(row=8,column=6)
        tbxBottled_water=ctk.CTkEntry(self,width=100)
        tbxBottled_water.grid(row=9,column=6)
        tbxPotatoes=ctk.CTkEntry(self,width=100)
        tbxPotatoes.grid(row=10,column=6)
        tbxOil=ctk.CTkEntry(self,width=100)
        tbxOil.grid(row=11,column=6)
        tbxSalt=ctk.CTkEntry(self,width=100)
        tbxSalt.grid(row=12,column=6)
        tbxFry_containers=ctk.CTkEntry(self,width=100)
        tbxFry_containers.grid(row=13,column=6)
        tbxDish_soap=ctk.CTkEntry(self,width=100)
        tbxDish_soap.grid(row=14,column=6)

        #Create Labels
        lblAmount=ctk.CTkLabel(self,text='Enter the amount of stock you need',text_color='Red',font=('Times',25),fg_color='gray')
        lblAmount.grid(row=2,column=1)

        lblBuns=ctk.CTkLabel(self,text='Buns',text_color='red',fg_color='black')
        lblBuns.grid(row=3,column=1)
        lblBeef_patty=ctk.CTkLabel(self,text='Beef Patties',text_color='red',fg_color='black')
        lblBeef_patty.grid(row=4,column=1)
        lblChicken_breasts=ctk.CTkLabel(self,text='Chicken breasts',text_color='red',fg_color='black')
        lblChicken_breasts.grid(row=5,column=1)
        lblAvocados=ctk.CTkLabel(self,text='Avocados',text_color='red',fg_color='black')
        lblAvocados.grid(row=6,column=1)
        lblBacon=ctk.CTkLabel(self,text='Bacon',text_color='red',fg_color='black')
        lblBacon.grid(row=7,column=1)
        lblJalapenos=ctk.CTkLabel(self,text='Jalapenos',text_color='red',fg_color='black')
        lblJalapenos.grid(row=8,column=1)
        lblLettuce=ctk.CTkLabel(self,text='Lettuce',text_color='red',fg_color='black')
        lblLettuce.grid(row=9,column=1)
        lblTomatoes=ctk.CTkLabel(self,text='Tomatoes',text_color='red',fg_color='black')
        lblTomatoes.grid(row=10,column=1)
        lblCheese_slices=ctk.CTkLabel(self,text='Cheese slices',text_color='red',fg_color='black')
        lblCheese_slices.grid(row=11,column=1)
        lblOnions=ctk.CTkLabel(self,text='Onions',text_color='red',fg_color='black')
        lblOnions.grid(row=12,column=1)
        lblPickles=ctk.CTkLabel(self,text='Pickles',text_color='red',fg_color='black')
        lblPickles.grid(row=13,column=1) 
        lblKetchup=ctk.CTkLabel(self,text='Ketchup',text_color='red',fg_color='black')
        lblKetchup.grid(row=3,column=5)
        lblMustard=ctk.CTkLabel(self,text='Mustard',text_color='red',fg_color='black')
        lblMustard.grid(row=4,column=5)
        lblMayonnaise=ctk.CTkLabel(self,text='Mayonnaise',text_color='red',fg_color='black')
        lblMayonnaise.grid(row=5,column=5)
        lblBurger_wrappers=ctk.CTkLabel(self,text='Burger wrappers',text_color='red',fg_color='black')
        lblBurger_wrappers.grid(row=6,column=5)
        lblNapkins=ctk.CTkLabel(self,text='Napkins',text_color='red',fg_color='black')
        lblNapkins.grid(row=7,column=5)
        lblSoda_cans=ctk.CTkLabel(self,text='Soda cans',text_color='red',fg_color='black')
        lblSoda_cans.grid(row=8,column=5)
        lblBottled_water=ctk.CTkLabel(self,text='Bottled water',text_color='red',fg_color='black')
        lblBottled_water.grid(row=9,column=5)
        lblPotatoes=ctk.CTkLabel(self,text='Potatoes',text_color='red',fg_color='black')
        lblPotatoes.grid(row=10,column=5)
        lblOil=ctk.CTkLabel(self,text='Oil',text_color='red',fg_color='black')
        lblOil.grid(row=11,column=5)
        lblSalt=ctk.CTkLabel(self,text='Salt',text_color='red',fg_color='black')
        lblSalt.grid(row=12,column=5)
        lblFry_containers=ctk.CTkLabel(self,text='Fry containers',text_color='red',fg_color='black')
        lblFry_containers.grid(row=13,column=5)
        lblDish_soap=ctk.CTkLabel(self,text='Dish soap',text_color='red',fg_color='black')
        lblDish_soap.grid(row=14,column=5)

        #Select a Supplier
        supplier_var = tk.StringVar(self)
        supplier_var.set("Select a Supplier")
        supplier_list = ['Supplier A', 'Supplier B', 'Supplier C', 'Supplier D']
        supplier_menu = tk.OptionMenu(self, supplier_var, *supplier_list)
        supplier_menu.grid(row=14,column=2,pady=10)

        submit_btn = ctk.CTkButton(self,text='Place Your Order',command=submit,fg_color='red',hover_color='orange')
        submit_btn.grid(row=18,column=2,pady=10)

        clear_btn = ctk.CTkButton(self,text='Clear',command=clear_fields,fg_color='red',hover_color='orange')
        clear_btn.grid(row=18,column=5,pady=10)
        
        

class Window5(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 5")
        self.geometry("1000x1000")
        #Image for the seliing product page
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')
        l1 = ctk.CTkLabel(self,text='', image=img1, width=320, height=360, anchor='center',compound='center')
        l1.place(x=0, y=0, relwidth=1, relheight=1)
        label=ctk.CTkLabel(self,text='Insert Customer Order!',text_color='Red',font=('Times',30))
        label.pack(side='top',pady=1)
        #top&bottom frames
        top_frame=ctk.CTkFrame(self,width=800,height=500)
        top_frame.pack(side='top',expand=True)
        bottom_frame=ctk.CTkFrame(self,width=800,height=500)
        bottom_frame.pack(side='top',expand=True)


        #burger frame
        burger_frame=ctk.CTkFrame(top_frame)
        burger_frame.pack(side='right',padx=10,expand=True)
        def display_option():
            
            if radio_var.get()=='other':
                display_label.configure(text='Please make a selection!')
            elif radio_var.get()=='cheese':
                display_label.configure(text='You have selected a cheese burger')
                                    
            elif radio_var.get()=='beef':
                display_label.configure(text='You have selected a beef burger')
                
            else:
                display_label.configure(text='You have selected a chicken burger')
                
            

        
        burger_label=ctk.CTkLabel(burger_frame,text='Choose the burger you want')
        burger_label.pack(pady=10)
        radio_var= ctk.StringVar(value='other')
        burger_one=ctk.CTkRadioButton(burger_frame,text='Cheese R54,90',value='cheese',variable=radio_var)
        burger_one.pack(pady=5)
        burger_two=ctk.CTkRadioButton(burger_frame,text='Beef R54,90',value='beef',variable=radio_var)
        burger_two.pack(pady=5)
        burger_three=ctk.CTkRadioButton(burger_frame,text='Chicken R59,90',value='chicken',variable=radio_var)
        burger_three.pack(pady=5)
        display_label=ctk.CTkLabel(burger_frame,text='',font=('Times',15))
        display_label.pack(pady=10)
        burger_button=ctk.CTkButton(burger_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=display_option)
        burger_button.pack(pady=10)

        #Toppings frames
        toppings_frame=ctk.CTkFrame(top_frame)
        toppings_frame.pack(side='left',padx=10,expand=True)
        def toppings_options():
            
            if topping_var.get()=='other':
                topping_label.configure(text='Please make a selection!')
            elif topping_var.get()=='bacon':
                topping_label.configure(text='You have selected a Bacon topping')
                
            elif topping_var.get()=='jalapeno':
                topping_label.configure(text='You have selected a Jalapeno topping')
                
            else:
                topping_label.configure(text='You have selected an Avocado topping')
                
            

        
        topping_label=ctk.CTkLabel(toppings_frame,text='Choose the extra topping you want')
        topping_label.pack(pady=10)
        topping_var= ctk.StringVar(value='other')
        topping_one=ctk.CTkRadioButton(toppings_frame,text='Bacon R10',value='bacon',variable=topping_var)
        topping_one.pack(pady=5)
        topping_two=ctk.CTkRadioButton(toppings_frame,text='Jalapeno R5',value='jalapeno',variable=topping_var)
        topping_two.pack(pady=5)
        topping_three=ctk.CTkRadioButton(toppings_frame,text='Avacado R15',value='avacado',variable=topping_var)
        topping_three.pack(pady=5)
        topping_label=ctk.CTkLabel(toppings_frame,text='',font=('Times',15))
        topping_label.pack(pady=10)
        topping_button=ctk.CTkButton(toppings_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=toppings_options)
        topping_button.pack(pady=10)

        #Sides frames
        side_frame=ctk.CTkFrame(bottom_frame)
        side_frame.pack(side='right',padx=10,expand=True)
        def side_option():
            
            if side_var.get()=='other':
                sides_label.configure(text='Please make a selection!')
            elif side_var.get()=='fries':
                sides_label.configure(text='You have selected fries')
                
            elif side_var.get()=='onion rings':
                sides_label.configure(text='You have selected onion rings')
                
            elif side_var.get()=='salad' :
                sides_label.configure(text='You have selected a salad')
                
            else:
                sides_label.configure(text='You have selected cheese balls')

            

        
        Top_label=ctk.CTkLabel(side_frame,text='Choose the Side you want')
        Top_label.pack(pady=10)
        side_var= ctk.StringVar(value='other')
        side_one=ctk.CTkRadioButton(side_frame,text='Fries R24,90',value='fries',variable=side_var,)
        side_one.pack(pady=5)
        side_two=ctk.CTkRadioButton(side_frame,text='Onion rings R24,90',value='onion rings',variable=side_var)
        side_two.pack(pady=5)
        side_three=ctk.CTkRadioButton(side_frame,text='Salad 29,90',value='salad',variable=side_var)
        side_three.pack(pady=5)
        side_four=ctk.CTkRadioButton(side_frame,text='Cheese balls R35,20',value='cheese balls',variable=side_var)
        side_four.pack(pady=5)
        sides_label=ctk.CTkLabel(side_frame,text='',font=('Times',15))
        sides_label.pack(pady=10)
        side_button=ctk.CTkButton(side_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=side_option)
        side_button.pack(pady=10)

        #Drinks frame
        drink_frame=ctk.CTkFrame(bottom_frame)
        drink_frame.pack(side='right',padx=10,expand=True)
        def drink_option():
            
            if drink_var.get()=='other':
                drink_label.configure(text='Please make a selection!')
            elif drink_var.get()=='coke':
                drink_label.configure(text='You have selected Coke')
                
            elif drink_var.get()=='sprite':
                drink_label.configure(text='You have selected Sprite')
                
            elif drink_var.get()=='fanta' :
                drink_label.configure(text='You have selected Fanta')
                
            else:
                drink_label.configure(text='You have selected Water')
                
            

        
        Main_label=ctk.CTkLabel(drink_frame,text='Choose the drink you want')
        Main_label.pack(pady=10)
        drink_var= ctk.StringVar(value='other')
        drink_one=ctk.CTkRadioButton(drink_frame,text='Coke R10',value='coke',variable=drink_var)
        drink_one.pack(pady=5)
        drink_two=ctk.CTkRadioButton(drink_frame,text='Sprite R10',value='sprite',variable=drink_var)
        drink_two.pack(pady=5)
        drink_three=ctk.CTkRadioButton(drink_frame,text='Fanta R10',value='fanta',variable=drink_var)
        drink_three.pack(pady=5)
        drink_four=ctk.CTkRadioButton(drink_frame,text='Water R8',value='water',variable=drink_var)
        drink_four.pack(pady=5)
        drink_label=ctk.CTkLabel(drink_frame,text='',font=('Times',15))
        drink_label.pack(pady=10)
        drink_button=ctk.CTkButton(drink_frame,text='Select',text_color='white',fg_color='red',hover_color='Orange',command=drink_option)
        drink_button.pack(pady=10)





        #Save the order to a texfile
        def save_selection():
            user_choice=[]
            current_time = datetime.now().strftime('%m-%d %H:%M:%S')
            burger_choice=radio_var.get()
            topping_choice=topping_var.get()
            side_choice=side_var.get()
            drink_choice=drink_var.get()
            user_choice.append(burger_choice)
            user_choice.append(topping_choice)
            user_choice.append(side_choice)
            user_choice.append(drink_choice)
            print(user_choice)
            order_number =random.randint(1, 100)
            cur.execute("SELECT SUM(R) FROM Item_Prices WHERE Item IN (?,?,?,?)", (user_choice))
            Total_price=cur.fetchone()
            
            
            order_file='orders.txt'
            file=open(order_file,'a')
            file.write('Order Number: '+str(order_number)+'\n')
            file.write('Burger: '+burger_choice+'\n')
            file.write('Topping: '+topping_choice+'\n')
            file.write('Side: '+side_choice+'\n')
            file.write('Drink: '+drink_choice+'\n')
            file.write('Total Price: $'+str(Total_price)+'\n')
            file.write('Date:'+current_time+'\n')
            file.write('-----------------------------------------\n')
            file.write('')
            file.close()
            
            messagebox.showinfo('Order Placed', f'Your Total is{Total_price[0]}')
            # save selection to database
            cur.execute('INSERT INTO orders (order_number, Burgers,Toppings,Sides,Drink,Total,Date) VALUES (?, ?,?,?,?,?,?)',(order_number,burger_choice,topping_choice,side_choice,drink_choice,Total_price[0] ,current_time))
            conn.commit()
            #cur.close()
        

        #Place order button
        order_button=ctk.CTkButton(side_frame,text='Place order',text_color='White',fg_color='red',hover_color='orange',command=save_selection)
        order_button.pack(pady=10)
 

class Window6(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 6")
        self.geometry("1000x1000")
        #image for inventory mananagement
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')

        l1 = ctk.CTkLabel(master=self,text='', image=img1, width=320, height=360, anchor='center',compound='center',)
        l1.place(x=0, y=0, relwidth=1, relheight=1)
        #inventory management function
        conn = sqlite3.connect('inventory.db')
        cur = conn.cursor()
        cur.execute('CREATE TABLE IF NOT EXISTS inventory(ItemID INTEGER PRIMARY KEY, ItemName TEXT, Quantity INTEGER, PricePerUnit REAL)')


        def submit():
            item_name = Item_Name.get()
            quantity = Quantity.get()
            price_per_unit = Price_Per_Unit.get()

            conn = sqlite3.connect('inventory.db')
            cur = conn.cursor()
            cur.execute("INSERT INTO inventory (ItemName, Quantity, PricePerUnit) VALUES (?,?,?)", (item_name, quantity, price_per_unit))
            conn.commit()
            #cur.close()


            Item_Name.delete('')
            Quantity.delete('')
            Price_Per_Unit.delete('')
        #Update stock function 
        def update():
            dialog1 =ctk.CTkInputDialog(text="Which item do you want to update?", title="Update" )

            name = dialog1.get_input()
            item_name = name
            if name:
                    dialog2 = ctk.CTkInputDialog(text="Enter the updated quantity", title="Quantity")
                    quantity = dialog2.get_input()
                    if quantity:
                        dialog3 = ctk.CTkInputDialog(text="Enter the updated price", title="Price per Unit")
                        price_per_unit = dialog3.get_input()
                        if price_per_unit:
                            conn = sqlite3.connect('inventory.db')
                            cur = conn.cursor()
                            cur.execute("UPDATE inventory SET Quantity=?, PricePerUnit=? WHERE ItemName=?", (quantity, price_per_unit, item_name))
                            conn.commit()
                            cur.close()
                        else:
                            dialog3.destroy()
                            dialog2.destroy()
                            dialog1.destroy()
                    else:
                        dialog1.destroy()
                        dialog2.destroy()
            else:
                dialog1.destroy()            

            

            

        #delete item from database 
        def delete():
            dialog = ctk.CTkInputDialog(text="Delete", title="Which item do you want to delete?")
            name = dialog.get_input()
            item_name = name
            conn = sqlite3.connect('inventory.db')
            cur = conn.cursor()
            cur.execute("DELETE FROM inventory WHERE ItemName=?", (item_name,))
            conn.commit()
            #cur.close()
        def check_stock():
            print('function runs')
            try:
              cur.execute('SELECT ItemName,Quantity FROM inventory  WHERE Quantity < 300')
              item=cur.fetchall()
              if item:
                  print('has something')
                  textbox.insert('0.0',item)
                  text='stock_orders.txt'
                  file=open(text,'a')
                  file.write('Low Stock Items:\n')
                  file.write('-----------------------------------------\n')
                  for item in item:
                      file.write(str(item)+'\n')
                      file.close()
              else:
                  print('has nothing')
            except Exception as e:
               print(e)
              
             
        
        


        Update_Label=ctk.CTkLabel(self,text="Update inventory",text_color='Red',font=('Times',30))
        Update_Label.grid(row=1, column=6)
        Insert_Label = ctk.CTkLabel(self, text="Add a new Item",text_color='Red',font=('Times',30),fg_color='black')
        Insert_Label.grid(row=3,column=1)
        Item_name_label = ctk.CTkLabel(self, text="Item Name",text_color='black')
        Item_name_label.grid(row=4, column=1, pady=20)
        Quantity_label = ctk.CTkLabel(self, text="Quantity",text_color='black')
        Quantity_label.grid(row=5, column=1, pady=20)
        Price_label = ctk.CTkLabel(self, text="Price Per Unit",text_color='black')
        Price_label.grid(row=6, column=1, pady=20)

        Item_Name = ctk.CTkEntry(self,width=100)
        Item_Name.grid(row=4, column=2, pady=20)
        Quantity = ctk.CTkEntry(self,width=100)
        Quantity.grid(row=5, column=2, pady=20)
        Price_Per_Unit = ctk.CTkEntry(self,width=100)
        Price_Per_Unit.grid(row=6, column=2, pady=20)
       
        textbox = ctk.CTkTextbox(self,width=300,height=300 ,fg_color='gray')
        textbox.grid(row=25,column=3)
        submit_btn = ctk.CTkButton(self, text="Add record to database",fg_color='red',hover_color='orange', command=submit)
        submit_btn.grid(row=8, column=2)

        update_btn = ctk.CTkButton(self, text="Update record",fg_color='red',hover_color='orange', command=update)
        update_btn.grid(row=8, column=3)
        
        #Checking stock available
       
                #print(f'{item[0]} is low in stock with only {item[1]} units')
       

        check_stock_btn = ctk.CTkButton(self, text="Check stock",fg_color='red',hover_color='orange', command=check_stock)
        check_stock_btn.grid(row=8, column=4)

        delete_btn = ctk.CTkButton(self, text="Delete record",fg_color='red',hover_color='orange', command=delete)
        delete_btn.grid(row=8, column=5, columnspan=10)


class Window7(tk.Toplevel):
    def __init__(self, parent):
        super().__init__(parent)
        self.title("Window 6")
        self.geometry("1000x1000")
        #image for inventory mananagement
        img1=ImageTk.PhotoImage(Image.open('LOG.jpg'),size='large')

        l1 = ctk.CTkLabel(master=self,text='', image=img1, width=320, height=360, anchor='center',compound='center',)
        l1.place(x=0, y=0, relwidth=1, relheight=1)    
        Label=ctk.CTkLabel(self,text='View monthly reports',text_color='Red',font=('Times',25),fg_color='black')
        Label.pack(side='top',pady=0.5)
        conn=sqlite3.connect('foodtruck.db')
        cur=conn.cursor()
        #Monthly report 

        #put report into textfile
        report_file='report.txt'
        file=open(report_file,'a')
        file.write('Monthly report')
        file.write('-----------------------------')


        #shows total sales for the month
        def view_total_sales():
            cur.execute("SELECT SUM(Total) FROM orders WHERE strftime('%m', Date) =?", (datetime.now().month,))
            total_sales = (cur.fetchone()[0])
            print(total_sales)
            report_file='report.txt'
            file=open(report_file,'a')
            file.write(f'Total Sales for the month of {datetime.now().strftime("%B")} are: ${total_sales:.2f}\n')
            textbox.insert('0.0',total_sales)
        #shows best selling burger
        def view_best_selling_burger():
            cur.execute("SELECT Burgers, SUM(Total) FROM orders GROUP BY Burgers ORDER BY SUM(Total) DESC LIMIT 1")
            best_selling_burger = cur.fetchone()
            print(best_selling_burger)
            report_file='report.txt'
            file=open(report_file,'a')
            file.write(f'Best Selling Burger: {best_selling_burger[0]} with a total sales of: ${best_selling_burger[1]:.2f}\n')
            textbox.insert('0.0',best_selling_burger)


        #Shows best selling topping
        def view_best_selling_topping():
            cur.execute("SELECT Toppings, SUM(Total) FROM orders GROUP BY Toppings ORDER BY SUM(Total) DESC LIMIT 1")
            best_topping=cur.fetchone()
            print(best_topping)
            report_file='report.txt'
            file=open(report_file,'a')
            file.write(f'Best Selling Topping: {best_topping[0]} with a total sales of: ${best_topping[1]:.2f}\n')
            textbox.insert('0.0',best_topping)
        #Shows best selling side    
        def view_best_selling_side():
            cur.execute("SELECT Sides, SUM(Total) FROM orders GROUP BY Sides ORDER BY SUM(Total) DESC LIMIT 1")
            best_selling_side=cur.fetchone()
            print(best_selling_side)
            report_file='report.txt'
            file=open(report_file,'a')
            file.write(f'Best Selling Side: {best_selling_side[0]} with a total sales of: ${best_selling_side[1]:.2f}\n')
            textbox.insert('0.0',best_selling_side)

        #Shows total orders for the month
        def view_total_orders():
            cur.execute("SELECT COUNT(*) FROM orders")
            total_orders=cur.fetchone()
            print(total_orders)
            report_file='report.txt'
            file=open(report_file,'a')
            file.write(f'Total Orders: {total_orders[0]}\n')
            
            textbox.insert('0.0',total_orders)
        
        
        button = ctk.CTkButton(self, text='View Total Sales', fg_color="red", command=view_total_sales)
        button.pack( padx=0.5, pady=0.5)

        button2 = ctk.CTkButton(self, text='View Best Selling Burger', fg_color="red", command=view_best_selling_burger)
        button2.pack(padx=0.5, pady=0.5)

        button3 = ctk.CTkButton(self, text='View Best Selling Topping', fg_color="red", command=view_best_selling_topping)
        button3.pack(padx=0.5,pady=0.5)

        button4 = ctk.CTkButton(self, text='View Best Selling Side', fg_color="red", command=view_best_selling_side)
        button4.pack(padx=0.5, pady=0.5)

        button5 = ctk.CTkButton(self, text='View Total Orders', fg_color="red", command=view_total_orders)

        button5.pack(padx=0.5, pady=0.5)
        #Create a textbox to show output
        textbox = ctk.CTkTextbox(self, fg_color='gray',text_color='white')
        textbox.pack(pady=15)

        file.close()
        conn.commit()
        #conn.close()
            
if __name__ == "__main__":
    app = MainApp()
    app.mainloop()
cur.close
