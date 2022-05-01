# Contexto
Con el fin de comprobar el comportamiento de nuestra página ante muchos usuarios intentando realizar peticiones simultáneas, hemos llevado a cabo una serie de pruebas de carga. Estas pruebas proporcionan información útil para saber si nuestra aplicación puede o no con diferentes cargas de trabajo.

# Prueba 1: 5 usuarios realizan peticiones durante 60 segundos
En esta primera prueba, cada usuario realiza diversas peticiones, como por ejemplo, obtener pedidos o diferentes tipos de productos. Los resultados son los siguientes:
![VerProductos5p60s](https://user-images.githubusercontent.com/90683174/166140334-c71da880-4f83-4637-bf92-c10d66e1c603.png)
![VerProductos5p60schart](https://user-images.githubusercontent.com/90683174/166140341-94c9a5b8-b83d-441d-b889-04ef343cdb83.png)

# Prueba 2: ahora con 60 usuarios simultáneos durante 60 segundos
Se realizan las mismas peticiones que antes, pero ahora con 60 usuarios, por lo que el número de peticiones aumentará considerablemente. A continuación mostramos los resultados obtenidos:
![VerProductos50personas60s](https://user-images.githubusercontent.com/90683174/166140385-0a6cae42-57a9-4e5f-a329-710d9045d999.png)
![VerProductos50p60schart](https://user-images.githubusercontent.com/90683174/166140391-af0e05c9-06bd-4a7d-9aa6-e94437458b42.png)

# Conclusiones
Como podemos ver en las imágenes, los resultados no son tan malos, a pesar de que haya un porcentaje de fallos. Este porcentaje de fallos se puede deber a varios factores, como por ejemplo la base de datos que se utilice. Aún así, el número de peticiones por debajo de 800ms es considerablemente alto. Finalmente, se puede ver como los resultados en ambas pruebas son prácticamente iguales, en proporción al número de usuarios y peticiones que gestiona cada una. Los resultados se pueden ver [aquí](https://unioviedo-my.sharepoint.com/:f:/g/personal/uo277603_uniovi_es/EkXD0wV6MmFHt_LGcC76QhEBQ9PMNGhE_Woo4h_Sjhxk7Q?e=WjcMXJ)
