# ¿Qué hacer cuando recién tenemos una base de datos?
## Ejemplo con el problema de House Prices de Kaggle

### Reglas generales
- Nunca modificar los datos originales: cargarlos en `train_original` y trabajar sobre copias.
- Toda corrección vive en código reutilizable (la función `limpiar` o el pipeline), nunca en una celda suelta.
- El notebook se debe poder correr de arriba a abajo y dar el mismo resultado.

### 1. Conocer el problema y el objetivo que se quiere resolver con los datos
- Entender el contexto del negocio y lo que se quiere resolver.
- ¿Qué representa cada fila? En House Prices, una casa vendida.
- ¿Qué se predice y con qué métrica se evalúa? En House Prices es el precio, evaluado con el error sobre el logaritmo del precio.
- Leer el diccionario de datos completo (`data_description.txt`).

### 2. Diagnóstico descriptivo (solo mirar, no modificar)
- Dimensiones de train y test.
- Tabla de perfil: tipo, % de nulos, valores únicos y muestra de valores por columna.
- Revisar variables de texto: números disfrazados, valores fuera del catálogo, errores de digitación.
- Revisar las numéricas: códigos que son categorías, rangos imposibles, float por nulos.
- Revisar los nulos: ¿significan "no tiene" o "desconocido"?
- Duplicados y reglas cruzadas entre columnas.
- Comparar train y test: nulos o categorías que solo aparecen en uno de los dos.

**Resultado de esta fase: una tabla de decisiones** con columnas: columna(s), hallazgo, decisión y ¿aprende de los datos? (sí/no).

### 3. Aplicar los cambios que no aprenden de los datos (limpieza)
- Todo lo que en la tabla dice "no" va a una sola función `limpiar(df)`.
- Aplicarla igual a `train.csv` y a `test.csv`.
- Volver a correr la tabla de perfil para verificar que los cambios hicieron lo esperado.

### 4. Partición en train y validación (o validación cruzada)
- En Kaggle el test ya viene separado y no tiene la variable objetivo: la partición se hace sobre `train.csv`.

### 5. Análisis descriptivo y exploratorio solo con train
Distribuciones de las variables cuantitativas, variables principales, correlaciones, outliers. Acá suelen aparecer nuevos hallazgos: se agregan a la tabla de decisiones y se incorporan a la función `limpiar` (o al pipeline, si aprenden de los datos).

### 6. Todos los cambios que aprenden de los datos
Todo lo que en la tabla dice "sí" va al `ColumnTransformer` dentro del pipeline: imputación con estadísticos, escalado, one-hot. El `fit` se hace solo con train.

### 7. Modelar, evaluar e iterar
- Validación cruzada, comparar modelos, ajustar.
- Si una decisión de limpieza resulta mala, se cambia en la función o en el pipeline, y todo se vuelve a correr desde el principio.
- Al final: reentrenar el pipeline con todo `train.csv` y predecir `test.csv` para el envío.












## Análisis con variables de tipo string. 
Esto es lo primero que vamos a realizar. A este punto ya se conoce el número de filas, el número de columnas y cuales de ellas por defecto son de tipo string. Lo que hay que hacer con estas es: 

**Paso 1.** Es importante entender según la herramienta con la que se esta trabajando que es un nulo. En House Prices, el texto "NA" significa (no tiene) pero pandas lo lee como nulo por defecto y se confunde con lo que en verdad son nulos. Es decir, muchos de los nulos no son necesariamente datos faltantes sino que los creó pandas al leer. 

Para esto hay dos opciones: 
- Leer los datos sin convertir nada con: `keep_default_na=False`. 
- Dejar que se conviertan en nulos y corregirlos luego con un método de imputación. 

**Paso 2.** Tabla resúmen para todas las variables de tipo string con la cual se empezarán a tomar desiciones importantes. 

```python
resumen = pd.DataFrame({
    "n_unicos":  datos[datos_str].nunique(), # número de valores únicos
    "pct_nulos": datos[datos_str].isna().mean().round(3), # porcentaje de valores nulos
    "pct_moda":  datos[datos_str].apply(lambda s: s.value_counts(normalize=True).iloc[0]).round(3), # porcentaje de valores que son el dato que más se repite
    "valores":   datos[datos_str].apply(lambda s: sorted(s.dropna().unique())[:8]), # primeros 8 valores únicos
    # s.dropna() es eliminar valores nulos, s.unique() obtiene los valores únicos y sorted() los ordena.
}).sort_values("n_unicos")
resumen
```

A partir de la anterior data frame construido a partir de los valores de la información de las variables se pueden anotar ciertas deciciones importantes para aplicar en la limpieza, tales como: 

- **n_unicos**: Me dice si una variable categórica o no. Si el número de valores únicos es igual al número de filas del data-set puede ser directamente el id de cada registro o un valor abierto donde cada persona diferente puso algo. Sin embargo, si es un valor pequeño se puede concluir que es una variable categórica. 

Luego, es importante hacer distinción haciendo uso del diccionario si la variable es categorica ordinal con un orden estipulado, categórica ordinal de calidad o directamente nominal, esto es importante estipularlo pues un modelo no recibe letras, solo números y luego de la partición de los datos hay que hacer estas transformaciones como one-hot. Para cada ordinal con escala propia se necesita un mapeo distinto así que es importante tener esto anotado. 

- **pct_nulos**: A patir de esta variable se puede observar rápidamente que si una variable tiene el 90% o más de eso nulo, entonces pues no genera variablidad y lo mejor será elminarla. Si el porcentaje de nulos es menor al 90% es importante análizar este comportamiento y realizar una imputación de nulos en los respectivos casos. 

- **pct_moda**: Con esta variable se puee visualizar si por ejemplo el 90% de los datos de una variable son el mismo, es decir, no aporta nada de variablidad y por ende lo mejor puede ser directamente eliminar estas variable. Aunque ojo, si se tiene duda, pues se puede dejar y luego decidir esto al ver su impotancia con relación a la varible objetivo, pues puede servir bastante en algún caso específico. 

**Paso 3**: Hacer la clasificación de las variables categóricas para decidir que tipo de mapeo se les harán para poder introducirlas al modelo.

**Paso 4**: Entender los nulos de las variables que no se eliminaron y pensar en un método de imputación. 

**Paso 5**: Valores fuera del diccionario que puedan ser mala digitación o que no estén en el mismo. 

**Paso 6**: Categorías casi constantes o muy raras. 
Moda > 99 %: la columna casi no varía. Por ejemplo, en Utilities casi todas las casas tienen el mismo valor. Candidata a eliminar.
Categorías con muy pocos casos (2 o 3 casas): el modelo no puede aprender nada de ellas. Puedes agruparlas en "Otra".

Ojo: eliminar una columna casi constante es una regla fija y puede ir en limpiar. Pero agrupar las categorías raras según su frecuencia aprende de los datos. Si lo haces, va al pipeline; el OneHotEncoder tiene el parámetro min_frequency para eso.