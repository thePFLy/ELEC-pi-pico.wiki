## Déscriptif de la carte
### Déscription
La carte comprend tout d'abord un microcontrôleur Raspberry Pi Pico qui gère l'ensemble des composants présents sur le PCB. Nous avons intégré un capteur ultrason qui nous permet de mesurer la distance entre l'objet et lui-même. Ce capteur est équipé d'un pont diviseur pour protéger le microcontrôleur.

Deux afficheurs 7 segments sont également présents pour afficher la valeur mesurée par le capteur. Ils sont protégés par des résistances et leur affichage est géré par un décodeur 7 segments.

Nous avons mis en place des transistors pour commuter entre les deux afficheurs 7 segments, afin de n'avoir besoin que d'un seul décodeur.

De plus, deux LED sont présentes pour indiquer à l'utilisateur si la valeur mesurée dépasse la limite établie par celui-ci.

### Mode d'emploi
1. Connecter le Raspberry Pi Pico à un ordinateur à l'aide d'un câble USB approprié.
2. Allumez le Raspberry Pi Pico en le branchant sur une source d'alimentation.
3. Sur ordinateur, démarrez l'application qui comprend l'interface graphique (GUI).
4. Une fois l'application lancée, recherchez l'option permettant de définir la distance limite.
5. Entrez la distance limite souhaitée dans l'interface de l'application. Assurez-vous de comprendre que la distance est mesurée en face du capteur.
6. Une fois que la distance limite est définié, l'application utilisera cette valeur pour effectuer des mesures et fournir des résultats en fonction de la distance réelle mesurée par le capteur ultrason du Raspberry Pi Pico.


## Schémas
**Schéma éléctronique logique**  
![image](https://github.com/thePFLy/ELEC-pi-pico/assets/92318644/ecefe8e4-9664-4519-995a-a88c191feec2)

**Schéma du PCB**  
![image](https://github.com/thePFLy/ELEC-pi-pico/assets/92318644/f43c92ba-780f-42d6-928e-767eb3e331c4)


## Codes
**Code MycroPython (pico)**

```import machine, time, _thread
from machine import Pin

# ultrasonic sensor ---------------------------------------------------------------------
# pin 40, VBUS -> [output] SR04 vcc
# pin 32, GP27 -> [PWM output] SR04 trig, at least 10µs psaced by at least 60µs
# pin 31, GP26 -> [PWM input] SR04 echo, read lenght for sistance (PW/58 = distance cm)
# GND

# 7 segment driver ----------------------------------------------------------------------
# pin 40, VBUS -> [output] CD4511 vcc(16), LT(3), BL(4)
# pin 29, GP22 -> [output] 7 seg 1 dot separator
# pin 27, GP21 -> [output] CD4511 D1(1)
# pin 26, GP20 -> [output] CD4511 D2(2)
# pin 25, GP19 -> [output] CD4511 D3(6)
# pin 24, GP18 -> [output] CD4511 D0(7)
# GND (8)

# transistors ---------------------------------------------------------------------------
# pin 22, GP17 -> [output] TRANSISTOR 7seg 1
# pin 21, GP16 -> [output] TRANSISTOR 7seg 2

# LEDs ----------------------------------------------------------------------------------
# pin , GP12 -> [output] green LED
# pin , GP13 -> [output] red LED
# GND

# CODE ----------------------------------------------------------------------------------

#pins setup
sensor_trig = Pin(27, mode=Pin.OUT)
sensor_echo = Pin(26, mode=Pin.IN)

data_0 = Pin(18, mode=Pin.OUT)
data_1 = Pin(21, mode=Pin.OUT)
data_2 = Pin(20, mode=Pin.OUT)
data_3 = Pin(19, mode=Pin.OUT)
data_dot = Pin(22, mode=Pin.OUT)

seg_1 = Pin(15, mode=Pin.OUT)
seg_2 = Pin(16, mode=Pin.OUT)

led_green = Pin(12, mode=Pin.OUT)
led_red = Pin(13, mode=Pin.OUT)
time.sleep_us(100)

#global variables
sensor_timeout = 30000
distance_cm = 0
distance_target = 50

#pins default values
sensor_trig.value(0)
data_0.value(0)
data_1.value(0)
data_2.value(0)
data_3.value(0)
data_dot.value(0)
seg_1.value(0)
seg_2.value(0)
led_green.value(1)
led_red.value(0)

def itob(n):
    if n == 0:
        return "00000000"
    numbers = str(int(n))+"0"
    out = [0,0,0,0,0,0,0,0]
    
    tmp = int(numbers[0])
    if tmp >= 8:
        out[0] = 1
        tmp -= 8
    if tmp >= 4:
        out[1] = 1
        tmp -= 4
    if tmp >= 2:
        out[2] = 1
        tmp -= 2
    if tmp >= 1:
        out[3] = 1
        
    tmp = int(numbers[1])
    if tmp >= 8:
        out[4] = 1
        tmp -= 8
    if tmp >= 4:
        out[5] = 1
        tmp -= 4
    if tmp >= 2:
        out[6] = 1
        tmp -= 2
    if tmp >= 1:
        out[7] = 1
        
    return out

# MAIN
uart = machine.UART(1, baudrate=9600, tx=Pin(4), rx=Pin(5))
#_thread.start_new_thread(display_thread, (distance_cm, ))
while True:
    # read usb
    if uart.any():
        received_data = uart.readline().decode().strip()
        if received_data == "exit":
            break
        print("Received data:", received_data)
        uart.write("ACK: " + received_data + "\n")
        
    # send pulse
    sensor_trig.value(0)
    time.sleep_us(5)
    sensor_trig.value(1)
    time.sleep_us(10)
    sensor_trig.value(0)

    #await response
    try:
        pulse_len = (machine.time_pulse_us(sensor_echo, 1, sensor_timeout))
        distance_cm = (pulse_len / 2) / 29.1
        time.sleep_us(15000)

    except:
        #allow timeout to happen whitout breaking everything (could be more precise tho)

        #display 0 if the sensor is too far from any objects
        distance_cm = 0
        
    #display led
    if distance_cm > distance_target:
        led_green.value(0)
        led_red.value(1)
    else:
        led_green.value(1)
        led_red.value(0)
        
    #display 7-seg
    tmp = itob(distance_cm)
    print(distance_cm, tmp)
    #print(tmp)
    seg_2.value(0)
    seg_1.value(1)
    data_0.value(tmp[4])
    data_1.value(tmp[5])
    data_2.value(tmp[6])
    data_3.value(tmp[7])
    time.sleep_us(20000)
    seg_1.value(0)
    seg_2.value(1)
    data_0.value(tmp[0])
    data_1.value(tmp[1])
    data_2.value(tmp[2])
    data_3.value(tmp[3])
```

**Code Python (interface)**
```
import tkinter
import tkinter.messagebox
import customtkinter

customtkinter.set_appearance_mode("System")
customtkinter.set_default_color_theme("blue")


class App(customtkinter.CTk):
    def __init__(self):
        super().__init__()

        # window
        self.title("Elec - project")
        self.geometry(f"{600}x{390}")

        # configure grid
        self.grid_columnconfigure((0, 1, 2), weight=1)
        self.grid_rowconfigure((0, 1, 2, 3, 4, 5, 6, 7, 8), weight=1)

        # create sidebar
        self.sidebar_frame = customtkinter.CTkFrame(self, width=140, corner_radius=0)
        self.sidebar_frame.grid(row=0, column=0, rowspan=4, sticky="nsew")
        self.sidebar_frame.grid_rowconfigure(4, weight=1)
        self.logo_label = customtkinter.CTkLabel(self.sidebar_frame, text="Elec - project", font=customtkinter.CTkFont(size=20, weight="bold"))
        self.logo_label.grid(row=0, column=0, padx=20, pady=(20, 10))
        self.appearance_mode_label = customtkinter.CTkLabel(self.sidebar_frame, text="Appearance Mode:", anchor="w")
        self.appearance_mode_label.grid(row=5, column=0, padx=20, pady=(10, 0))
        self.appearance_mode_optionemenu = customtkinter.CTkOptionMenu(self.sidebar_frame, values=["Light", "Dark", "System"],
                                                                       command=self.change_appearance_mode_event)
        self.appearance_mode_optionemenu.grid(row=6, column=0, padx=20, pady=(10, 10))
        self.scaling_label = customtkinter.CTkLabel(self.sidebar_frame, text="UI Scaling:", anchor="w")
        self.scaling_label.grid(row=7, column=0, padx=20, pady=(10, 0))
        self.scaling_optionemenu = customtkinter.CTkOptionMenu(self.sidebar_frame, values=["80%", "90%", "100%", "110%", "120%"],
                                                               command=self.change_scaling_event)
        self.scaling_optionemenu.grid(row=8, column=0, padx=20, pady=(10, 20))
        

        # create main entry + button
        self.entry = customtkinter.CTkEntry(self, placeholder_text="Minimal distance")
        self.entry.grid(row=3, column=1, columnspan=2, padx=(20, 0), pady=(20, 20), sticky="nsew")

        self.main_button_1 = customtkinter.CTkButton(master=self, fg_color="transparent", border_width=2, command = self.sidebar_button_event,text_color=("gray10", "#DCE4EE"))
        self.main_button_1.grid(row=3, column=3, padx=(20, 20), pady=(20, 20), sticky="nsew")
        self.main_button_1.configure(text="Change minimal distance")

        # create slider + progressbar frame
        self.slider_progressbar_frame = customtkinter.CTkFrame(self, fg_color="transparent")
        self.slider_progressbar_frame.grid(row=1, column=3, padx=(20, 0), pady=(20, 0), sticky="nsew")
        self.slider_progressbar_frame.grid_columnconfigure(0, weight=1)
        self.slider_progressbar_frame.grid_rowconfigure(4, weight=1)
        self.slider_2 = customtkinter.CTkSlider(master=self.slider_progressbar_frame, from_=20, to=400, number_of_steps=380,orientation="vertical", command=self.slider_event)
        self.slider_2.grid(row=0, column=1, rowspan=5, padx=(10, 10), pady=(10, 10), sticky="ns")
        self.appearance_mode_optionemenu.set("Dark")
        self.scaling_optionemenu.set("100%")


        # create numbers displayer
        # displayer of distance
        self.distance_displayer: str = '0'
        self.label_distance = customtkinter.CTkLabel(self.master, text=self.distance_displayer, font=customtkinter.CTkFont(size=100, weight="bold"))
        self.label_distance.place(relx=0.53, rely=0.4, anchor='center')

        # change distance displayer
        self.distance_change_displayer: str = '50'
        self.label_distance = customtkinter.CTkLabel(self.master, text=self.distance_change_displayer, font=customtkinter.CTkFont(size=50, weight="bold"), text_color='#3579ae')
        self.label_distance.place(relx=0.8, rely=0.4, anchor='center')
        self.distance_change_displayer_format: str = 'cm'
        self.label_distance_format = customtkinter.CTkLabel(self.master, text=self.distance_change_displayer_format, font=customtkinter.CTkFont(size=20, weight="normal"), text_color='#3579ae')
        self.label_distance_format.place(relx=0.8, rely=0.5, anchor='center')


    def slider_event(self, value):
        self.entry.delete(0, len(self.entry.get()))
        value_int = int(value)
        self.entry.insert(0, str(value_int))
        

    def change_appearance_mode_event(self, new_appearance_mode: str):
        customtkinter.set_appearance_mode(new_appearance_mode)


    def change_scaling_event(self, new_scaling: str):
        new_scaling_float = int(new_scaling.replace("%", "")) / 100
        customtkinter.set_widget_scaling(new_scaling_float)


    def sidebar_button_event(self):
        if self.entry.get().isnumeric() and 20 <= int(self.entry.get()) <= 400:
            self.distance_change_displayer = self.entry.get()
            self.label_distance.configure(text=self.distance_change_displayer)
            self.slider_2.set(int(self.entry.get()))
        else:
            print("no valid arg entered")
            pass


if __name__ == "__main__":
    app = App()
    app.mainloop()
```

## Tests
* Communication serial : Nous avons vérifié la communication serial entre le Raspberry Pi Pico et l'ordinateur. Nous avons transmis des données entre les deux dispositifs pour nous assurer que la communication se déroule correctement.

* Affichage sur les 7 segments : Nous avons testé l'affichage des valeurs mesurées sur les afficheurs 7 segments. Nous avons vérifié que les chiffres étaient correctement affichés et que les transitions entre les différentes valeurs étaient fluides.

* Conversion binaire : Nous avons effectué des tests pour vérifier la précision de la conversion binaire des données mesurées. Nous avons comparé les valeurs affichées sur les 7 segments avec les valeurs attendues, en nous assurant que la conversion binaire était correcte.

* Communication avec le capteur ultrason : Nous avons testé la communication entre le Raspberry Pi Pico et le capteur ultrason. Nous avons mesuré différentes distances et nous sommes assurés que les valeurs mesurées correspondaient aux distances réelles. Nous avons également vérifié que le capteur ultrason était correctement configuré et fonctionnait de manière fiable.

## Conformité par rapport au cahier des charges


## Caractéristiques techniques
* Raspberry Pi PICO
* **Sonde à ultrasons HC-SR04**:  
Tension d'alimentation de 5V DC.  
Ondes ultrasonores à une fréquence de 40 kHz.  
Capable de mesurer des distances allant de 2 cm à environ 400 cm.  
Angle de détection d'environ 15 degrés.  
Fonctionne dans une plage de température allant de -10°C à 70°C.  

* **Décodeur 7 segments à cathode communes 4511**  
Décodeur BCD vers 7 segments à cathodes communes.  
Accepte des entrées en code binaire décimal (BCD) de 4 bits (D0, D1, D2, D3).  
Fonctionne avec une tension d'alimentation typique de 5V DC.  
Les broches d'entrée (D0, D1, D2, D3) sont normalement actives à un niveau logique bas (0) pour représenter les chiffres en BCD.  

* **Résistances**:  
100, 200, 470,  
* Transistors 2N2222:  
Type NPN
Le courant de collecteur maximum (Ic) du 2N2222 est d'environ 800 mA (milliampères). La tension de collecteur maximum (Vc) est d'environ 30 V (volts).  
La fréquence de transition du 2N2222 est d'environ 300 MHz  

* Afficheur 7 segment:  
cathode commune

