def calcular_imposto (renda):
if renda <= 3000:
   return 0
elif renda <= 6000:
return (renda - 3000) * 0.10
else:
imposto_parcial = (6000 - 300) * 0.10
imposto_adicional = (renda - 6000) * 0.20
return imposto_parcial + imposto_adicional
def main ():
renda = float(input("Digite a sua renda :R$ "))
if renda < 0:
    printf ("A renda não pode ser negativa .")
   return 
 imposto = calcular _imposto (renda)
 printf (f"imposto de renda devido :R$ {imposto:."})
