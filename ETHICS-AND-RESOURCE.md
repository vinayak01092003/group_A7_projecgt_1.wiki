# ETHICS AND SUSTAINABILITY ASSESSMENT.
<img src="https://user-images.githubusercontent.com/120010206/219323792-cb3ed368-bc27-41ab-8082-44712474085c.png" height="500" width="500"/>|<img src="https://user-images.githubusercontent.com/120010206/219324467-5925b7dc-ac1b-4df6-ae28-0f5183777847.png" height="500" width="500"/>|
<img src="https://user-images.githubusercontent.com/120010206/219329366-b67cf262-0970-4d5f-a0a0-07c21bbe692d.png" height="500" width="500"/>|
<img src="https://user-images.githubusercontent.com/120010206/219599161-62c47062-814b-407e-9358-e1615b4028d6.png" height="500" width="500"/>|




## RESOURCE SPECIFICATION
SL.NO|COMPONENTS|QUANTITY|IMAGES|
-----|----------|--------|------|
1|ARDUINO UNO|1|<img src="https://user-images.githubusercontent.com/120010206/210355415-344d23c3-bb62-4f1e-9c44-58e4a8749209.png" height="100" width="100"/>|
2|IR SENSOR|1|<img src="https://user-images.githubusercontent.com/120010206/210353284-842d0794-46ae-4a48-9884-e075412b39fe.png"  height="100" width="100"/>|
3|BREADBOARD|1|<img src="https://user-images.githubusercontent.com/120010206/210358670-26a229af-29e5-4f9e-bc6e-fbf12fa17379.png" height="100" width="100"/>|
4|SERVO MOTOR|1|<img src="https://user-images.githubusercontent.com/120010206/210354180-1f4b6cde-551f-44b2-aedb-b8c6e8a47806.png" height="100" width="100"/>|
5|CLAMPS|4|


# MOTOR SELECTION
## MASS CALCULATION

### MASS OF SERVO MOTOR
10gms

# MASS OF DOOR
=(L=73mm,W=4mm,H=126mm)

VOLUME=(73*4*126)mm

VOLUME=36,792mm^3

VOLUME=36.792cm^3

MASS=density * volume
     density of a foam=0.42g/cm^3

MASS=0.42 * 36.792cm^3
    =15.452gms=0.015452kg

|MASS=0.015452kg|
|---------------|

# LOAD ON SINGLE SERVO MOTOR
=0.015452kg

NOW, T=f * r
     
     F=mg
     
     F=m
     
     F=0.015452 * 0.4
    
|F=0.0061808|
|-----------|

T=f * r

=0.0061808 * 3cm

T=0.0185424,SOF=1.5

THEREFORE T=0.0185424 * 1.5

|T=0.0278136kgcm|
|---------------| 

## ADAPTOR SELECTION
SL.NO|COMPONENTS|VOLTAGE|QUANTITY|C|TOTAL C|
-----|----------|------|--------|-|-------|
|1|SERVO MOTOR|5|1|650ma|650ma|
|2|IR SENSOR|5|2|100ma|200ma|
|3|AURDINO|5|1|400ma|400ma|

=1250ma * 1.5

total = 1875ma

select the adapter of 5V/12V
                      
                     =2a
