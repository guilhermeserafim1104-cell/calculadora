# calculadora
    while True:
      print("Escolha uma operação")
      print("1.Soma")
      print("2.Subtração")
      print("3.Multiplicação")
      print("4.Divisão")
      
      escolha=input("Qual operação você escolhe: ")
    
      if escolha=="1":
        print("Você escolheu soma")
        
      elif escolha=="2":
        print("Você escolheu subtração")
    
      elif escolha=="3":
        print("Você escolheu multiplicação")
  
      elif escolha=="4":
        print("Você escolheu divisão")
    
      else:
        print("OPERAÇÃO INVÁLIDA")
  
      num1=float(input("Primeiro número:  "))
      num2=float(input("Segubdo número:  "))
  
      if escolha=="1":
        print(f"{num1}+{num2}={num1+num2}")
    
      elif escolha=="2":
        print(f"{num1}-{num2}={num1-num2}")
    
      elif escolha=="3":
        print(f"{num1}x{num2}={num1*num2}")
    
      elif escolha=="4":
        if num2!=0:
          print(f"{num1}/{num2}={num1/num2}")
    
        else:
          print("ERRO! DIVISÃO POR ZERO")
    
      else:
        print("OPERAÇÃO INVÁLIDA")
  
      print("---------------------------------------------")
