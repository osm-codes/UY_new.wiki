
Todo código postal es relativo a un departamento, capital departamental o municipio. La relación puede ser contextual (por ejemplo residentes hablando)  o explícita &mdash; por el geocódigo de jurisdicción nominal. Todavia, em certas situações, por motivos técnicos ou por exemplo para ajustar as delimitações oficiais, é preciso recorrer ao "geocódigo postal absoluto". Por exemplo [`UY~3D8DM`](https://osm.codes/UY~3D8DM). O primeiro dígito do geocódigo postal absoluto representa uma "célula de cobertura do Uruguai".

## Grade L0 de cobertura em base32

Grade rotulada conforme **geocódigos postais**, usando a base32. 

![image](https://user-images.githubusercontent.com/1651447/193483610-c90fc5aa-1977-46a7-9a8c-9ae81a880b1e.png)

Na grade postal cada célula é subdividida em 32 células menores, rotuladas por 2 dígitos: o primeiro representa a célula-mãe (cobertura) e o segundo é uma de suas 32 células.

![image](https://user-images.githubusercontent.com/1651447/193483809-889da970-b259-4858-903f-1e1e93bcafb2.png)

Por exemplo sobre Montevideo:

![image](https://user-images.githubusercontent.com/1651447/193484375-06ab3939-97f3-4bc7-b76b-0b4654d91034.png)

