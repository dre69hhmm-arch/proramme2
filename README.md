# proramme2
```python
print("                 calculatrice                 ")
print("bonjour à cette platforme")
while True:    
    try:
       a=(input("veuillez vous saisir le 1ère nombre"))
       if a=="stop":
         break
       a = float(a)
       b= (input("veuillez vous saisir le 2ème nombre "))
       if b=="stop":
         break
         b = float(b)  
    except:
        print("écris seulement des chiffres")
        continue
    reponse=input("quelle opération dont tu veux l'exécuter(+  /  -   *  )")
    reponse=reponse.strip().lower().replace(" ","")
    if reponse=="+":
        print(float(a+b))
    elif reponse=="/":
        if  b==0:
            print("error")
        else:
            print(float(a/b))
    elif reponse=="-":
        print(float(a-b))
    elif reponse=="*":
        print(float(a*b))
    else:
        print("opération inconnue")


                
``` python

