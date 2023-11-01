Welcome to the Escuderia_IHA wiki!

# Diagrama de Flujo
![Captura de pantalla de 2023-10-25 21-00-05](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/e51b5530-ee65-4b6a-851c-1197f61857f1)

# Wireframes
1. ## Index
![Captura de pantalla 2023-10-25 130904](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/6332db9e-3421-4294-b8d1-892a0eac5bb6)

2. ## Game
![Captura de pantalla 2023-10-25 130948](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/12095365-ee1d-4514-9171-4221cfc9d78d)

3. ## Win
![Captura de pantalla 2023-10-25 131029](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/1e856302-661b-41d8-8ecc-532f381a3e6f)

4. ## Lose
![Captura de pantalla de 2023-10-25 20-57-48](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/73f692f5-5527-4a75-a689-5ae6d2e6bc76)

5. ## Ranking
![Captura de pantalla 2023-10-25 131125](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/dfba1214-fa0c-4673-b9ad-1160c1988b3a)

# Paleta de colores
![Paleta_5colores](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/f6e9de1e-dcfb-4556-9895-e095eee67e96)

# Comodín del público
Cuando se hace clic en el comodín, la pantalla principal se bloqueará y aparecerá un 'pop-up' informativo que notificará al usuario que el público está votando. Esto irá acompañado de una animación de carga y una música apropiada. Después de 15 segundos (cuando termine la música), el estado de carga se ocultará y el usuario podrá ver una representación gráfica de la simulación de la votación del público. Hemos elegido un período de 15 segundos para no prolongar demasiado la espera del usuario.
![comodinPublico](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/118919780/35ef130b-6a94-4975-8fa7-cef1cc00f486)

# Algoritmo de puntuacion
Para el algoritmo de puntuacion se tiendra en cuenta 3 cosas:
1. Has contestado las 18 preguntas correctamente.
2. La diferencia en milisegundos entre el tiempo cuando acabas y cuando has iniciado. (simbolizado en las formulas con D)
3. Intervalos de tiempo para calcular la puntacion.

Si terminas antes de que pase 1 minuto la formula de puntuacion sera: (12000 - D)* 2 + 18.

Si terminas entre 1 y 2 minutos la formula de puntuacion sera: 12000 - (D/2) + 18.

Si terminas entre 2 y 3 minutos la formula de puntuacion sera: (12000 - D) + 18.

Si terminas es mayor a 3 la formula de puntuacion sera: 18. (no tendra bono de rapidez)


