# encapsulation-task-private-variableclass Locker:
    def __init__(self,pin):
        self.__pin = pin
        
    def update_pin(self,old_pin,new_pin):
        if old_pin == self.__pin:
            self.__pin = new_pin
            print("pin successfully updated!")
        else:
            print("wrong old pin! access Denied,")
    
    def open_locker(self,entered_pin):
        if entered_pin == self.__pin:
            print("Locker Opened! Welcome")
        else:
            print("Wrong pin! Alarm ringing...")
            
 
my_locker = Locker(1234)
# my_locker.open_locker(1111)
my_locker.update_pin(1234,5678)

my_locker.open_locker(1234)


