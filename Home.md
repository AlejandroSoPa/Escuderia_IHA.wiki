Welcome to the Escuderia_IHA wiki!

# Diagrama de Flujo
![Captura de pantalla de 2023-10-25 21-00-05](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/e51b5530-ee65-4b6a-851c-1197f61857f1)

# Wireframes Web
1. ## Index
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/65cb1882-6b31-472f-aa00-62d7a1a70a64)

2. ## Game
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/abbdca59-e219-4696-8dd2-46ca78388257)

3. ## Win
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/957af7ac-ba04-4ff8-8cc6-3c6f0d2610c5)

4. ## Lose
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/724f699d-cd1b-4bff-a47d-fde0eff3dc0d)

5. ## Ranking
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/62a55a2b-8153-4df8-8fb1-15cfb3907edf)

6. ## Login
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/3b07125b-dc7b-4dc5-972a-4f8c77f5c88f)

7. ## Crear pregunta
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/d9b96c77-b597-4325-bb10-3cc0553b1201)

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

# Wireframes Responsive
1. ## Index
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/4b9f5f90-b0a7-40c7-b089-8d259cd260d4)

2. ## Game
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/089c3ef1-f355-4c1f-9a4b-941005656aca)

3. ## Win
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/83240522-9914-45d6-9c4a-24a128a255cd)

4. ## Lose
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/9bc2bb0a-75e7-4b36-ac50-1ad347d659d5)

5. ## Ranking
![image](https://github.com/AlejandroSoPa/Escuderia_IHA/assets/95918617/f31ccbf8-6000-4d66-ba3c-77e439d3122d)

