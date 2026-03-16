r = 1
t = [
  [" ", " ", " "],
  [" ", " ", " "],
  [" ", " ", " "]
]

def mostrar_tabuleiro():
  for l in t:
    for c in l:
      print(f" {c}|", end=" ")
    print()
    print("-----------")

def ganhador():
  if (t[0][0]=="X" and t[0][1]=="X" and t[0][2]=="X") or (t[1][0]=="X" and t[1][1]=="X" and t[1][2]=="X") or (t[2][0]=="X" and t[2][1]=="X" and t[2][2]=="X") or (t[0][0]=="X" and t[1][0]=="X" and t[2][0]=="X") or (t[0][1]=="X" and t[1][1]=="X" and t[2][1]=="X") or (t[0][2]=="X" and t[1][2]=="X" and t[2][2]=="X") or (t[0][0]=="X" and t[1][1]=="X" and t[2][2]=="X") or (t[0][2]=="X" and t[1][1]=="X" and t[2][0]=="X"):
    print("X ganhou")
    return True

  elif (t[0][0]=="O" and t[0][1]=="O" and t[0][2]=="O") or (t[1][0]=="O" and t[1][1]=="O" and t[1][2]=="O") or (t[2][0]=="O" and t[2][1]=="O" and t[2][2]=="O") or (t[0][0]=="O" and t[1][0]=="O" and t[2][0]=="O") or (t[0][1]=="O" and t[1][1]=="O" and t[2][1]=="O") or (t[0][2]=="O" and t[1][2]=="O" and t[2][2]=="O") or (t[0][0]=="O" and t[1][1]=="O" and t[2][2]=="O") or (t[0][2]=="O" and t[1][1]=="O" and t[2][0]=="O"):
    print("O ganhou")
    return True
    
while (r<=9):

  mostrar_tabuleiro()
  if (ganhador()):
    break
  
  l=int(input("Digite a linha: "))
  c=int(input("Digite a coluna: "))

  if t[l][c]==" ":
    if r%2==1:
      t[l][c] = "X"
    else:
       t[l][c] = "O"
  else:
    print("Espaço Ocupado")

  r+=1
