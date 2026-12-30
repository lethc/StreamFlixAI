# StreamFlix IA

Recomendador de películas hecho con Java, JSP y Weka. Eliges un género, tu edad y con qué frecuencia ves películas, y un árbol de decisión J48 te sugiere una de quince.

![Recomendación de Interstellar para una persona adulta que ve ciencia ficción con frecuencia alta](docs/capturas/recomendacion.png)

## Qué hace

- Entrena el árbol con el archivo de ejemplos cada vez que pides una recomendación.
- Muestra la película recomendada con su cartel, una descripción según el género y la precisión del modelo.
- Sugiere las otras dos películas del mismo género, dibujadas con un método recursivo.
- Enseña el árbol completo que generó Weka, para ver de dónde sale cada respuesta.

![Formulario con género, edad y frecuencia](docs/capturas/formulario.png)

## Cómo decide

El botón «Ver árbol de decisión J48» muestra las reglas que aprendió el modelo:

![Árbol J48 desplegado: primero separa por género y luego por frecuencia](docs/capturas/arbol.png)

Se lee de arriba abajo: si el género es Terror y la frecuencia es Baja, recomienda IT. El primer número entre paréntesis indica cuántos ejemplos llegaron a esa regla; el segundo, cuántos de ellos tenían otra película.

Con los datos actuales conviene saber que:

- **La edad no cambia el resultado.** El formulario la pide, pero al árbol le bastan el género y la frecuencia.
- **La precisión es de 11,11 %.** Se mide con validación cruzada de 10 particiones. Es baja porque solo hay 45 ejemplos para 15 películas, y muchos perfiles iguales aparecen con películas distintas. Acertar al azar daría 6,67 %.
- **MadMax, Superbad y TheMatrix** nunca salen como recomendación principal, solo entre las similares.

## Cómo ejecutarlo

Necesitas el JDK 21 o posterior y [Apache Tomcat 9](https://tomcat.apache.org/download-90.cgi). Weka 3.8.6 ya viene en el repositorio. Con Tomcat 10 o posterior no funciona tal cual, porque cambió los paquetes `javax` por `jakarta`.

### Con Eclipse

Usa Eclipse IDE for Enterprise Java and Web Developers.

1. Importa el proyecto con **File → Import → Existing Projects into Workspace**.
2. Añade tu Tomcat en **Window → Preferences → Server → Runtime Environments**, con el nombre `Apache Tomcat v9.0`.
3. Ejecuta el proyecto con **Run As → Run on Server**.

La dirección es `http://localhost:8080/streamflix/`. Si tu Tomcat usa otro puerto, cambia el 8080.

### Sin Eclipse

En Linux o macOS, con `CATALINA_HOME` apuntando a la carpeta de Tomcat:

```bash
git clone https://github.com/lethc/StreamFlixAI.git
cd StreamFlixAI
mkdir -p build
cp -r src/main/webapp build/streamflix
javac -encoding UTF-8 -d build/streamflix/WEB-INF/classes src/main/java/util/Recursividad.java
cp -r build/streamflix "$CATALINA_HOME/webapps/"
"$CATALINA_HOME/bin/catalina.sh" run
```

Luego abre <http://localhost:8080/streamflix/>.

## Los datos

Están en `src/main/webapp/data/peliculas.arff`, en el formato de Weka. Cada línea es un ejemplo con género, edad, frecuencia y película:

```text
Terror,Joven,Baja,IT
```

| Atributo | Valores |
| --- | --- |
| Género | Accion, Comedia, Terror, Drama, CienciaFiccion |
| Edad | Joven, Adulto |
| Frecuencia | Baja, Media, Alta |
| Película | 15, tres por género |

Para añadir una película:

1. Escribe su nombre en `@attribute recomendacion` y agrega sus ejemplos en `@data`.
2. Guarda el cartel en `src/main/webapp/img/` con el mismo nombre en minúsculas y extensión `.jpg`.
3. Súmala a las sugerencias de su género en `recomendar.jsp`.

## Cómo está organizado

```text
src/main
├── java/util/Recursividad.java   dibuja las películas similares
└── webapp
    ├── index.jsp                 formulario
    ├── recomendar.jsp            entrena, evalúa y muestra el resultado
    ├── data/peliculas.arff       ejemplos de entrenamiento
    ├── img/                      carteles
    └── WEB-INF/lib/weka.jar      Weka 3.8.6
```

## Conceptos aplicados

- Aprendizaje supervisado: clasificación con un árbol de decisión J48.
- Evaluación con validación cruzada.
- Recursividad.
- Desarrollo web con Java y JSP.

Es un proyecto académico. Los carteles pertenecen a sus respectivos estudios.
