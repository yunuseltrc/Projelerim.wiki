## 
YAZININ PDF. VERSİYONU: [Arduino seri haberleştirme.pdf](https://github.com/yunuseltrc/Projelerim/files/13995348/Arduino.seri.haberlestirme.pdf)
## 
ARDUİNO SERİ HABERLEŞME

Seri haberleşme nedir?
İki Arduino arasında RX (Receive) ve TX (Transmit) pinleri kullanılarak yapılan haberleşme yöntemine "seri haberleşme" denir. Seri iletişim, veri iletimi için bir cihazın (verici) TX pinini diğer cihazın (alıcı) RX pinine bağlamasıyla gerçekleştirilir. Verici cihaz, verileri seri olarak bit bit gönderirken, alıcı cihaz da bu verileri aynı sıra ile alır. Bu şekilde, iki Arduino arasında bilgi alışverişi sağlanır. Seri iletişim, UART (Universal Asynchronous Receiver-Transmitter) protokolü kullanılarak gerçekleştirilir ve Arduino'da yaygın bir haberleşme yöntemidir.

Arduino ile “seri haberleşme” yöntemiyle push buton ile led yakma:
Malzemeler;
-	Led diyot
-	Push buton  
-	10 k direnç
-	330 ohm direnç
-	9 adet jumper kablo

##

Bu malzemeleri kullanarak öncelikle devre bağlantısını aşağıda göründüğü gibi yapalım.


![DEVRE ŞEMASI](https://github.com/yunuseltrc/Projelerim/assets/157163400/37ac4434-54a5-4022-b538-771db66cad0e)

## 

Bu devrede aşağıdaki görsellerden de anlayacağınız üzere pull-up direnç bağlantısı yaptık.

Yaptığımız devredeki bağlantı şekli;


![](https://github.com/yunuseltrc/Projelerim/assets/157163400/695aa3da-037f-4c4d-aa17-b9ba7a0c8f93)


Pull-up bağlantı şekli;


![PULL-UP](https://github.com/yunuseltrc/Projelerim/assets/157163400/38d67bc9-7402-4e93-a199-b6f2b1eb0079)



Pull-up bağlantı nedir?

Pull-up ile buton bağlantısı, elektronik devrelerde kullanılan bir bağlantı yöntemidir. Bu yöntem, mikrodenetleyiciler veya diğer dijital cihazlarla butonların etkileşimini sağlamak için kullanılır.
Pull-up (yukarı çekme) ile buton bağlantısı, bir direnç ve bir buton kullanılarak gerçekleştirilir. Direnç, bir mikrodenetleyici pinini veya girişini, genellikle besleme gerilimine (Vcc) bağlar. Buton ise mikrodenetleyici pinini veya girişini toprağa bağlar.
Buton serbest bırakıldığında, direnç Vcc'ye bağlı olduğu için mikrodenetleyici pinine Vcc gerilimi uygulanır. Bu durumda, giriş "1" olarak algılanır. Butona basıldığında ise, buton mikrodenetleyici pini veya girişi toprağa bağlar ve giriş "0" olarak algılanır

## 
 
Son olarak her iki Arduino için kendi bağlantısına özel olarak kodunu yazıp yükleyelim.


Led bağlı Arduino için gereken kod;


![](https://github.com/yunuseltrc/Projelerim/assets/157163400/4312545d-457c-4d07-954b-c7266b1a3c83)



Buton bağlı Arduino için gereken kod;


![](https://github.com/yunuseltrc/Projelerim/assets/157163400/6fb22d09-7f0e-48ef-976b-429734efc31a)

