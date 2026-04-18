Bu projede ağın işlevselliğini sağlamak için aşağıdaki adımlar uygulanmıştır:



\-Her iki router üzerinde LAN ve WAN ayarları yapılmıştır.



\*Adana Router : Gig0/0/0 LAN: 192.168.1.1/24 IP adresi atanarak yerel ağın ağ geçidi olarak belirlendi. Gig0/0/1 WAN: 10.0.0.1/30 IP adresi ile İstanbul şubesine giden WAN hattı tanımlandı.



\*İstanbul Router :Gig0/0/1 LAN : 192.168.2.1/24 IP adresi atandı. Gig0/0/0 WAN: 10.0.0.2/30 IP adresi ile Adana şubesiyle bağlantı sağlandı.



\-Şubelerin birbirini tanımayacağı için routerlar üzerinde Static Routing yapılandırıldı.



\-Tüm cihazlar arasında ping testleri yapıldı.

