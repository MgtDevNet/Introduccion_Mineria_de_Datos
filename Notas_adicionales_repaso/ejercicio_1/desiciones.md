# Hallazgos durante el diagnóstico de los datos para la limpieza. 

## Hallazgos con las variables de texto

1. Las variables 'Street', 'Utilities', 'CentralAir', 'LandSlope', 'PavedDrive',
'BsmtCond', 'MiscFeature', 'Electrical', 'GarageQual', 'GarageCond','Heating', 'Functional', 'RoofMatl', 'Condition2' en sus datos, más del 90% de sus datos están repetidos en una sola categoría por lo que no aportan variabilidad. Cantidatas a ser eliminadas luego de ver su relación con la funcióin objetivo. 

2. Las variables ['Alley', 'PoolQC', 'MiscFeature'] tiene más de 90% de nulos en sus datos. Cantidata a ser eliminada. 

3. Tipo de transformación para las variables categóricas: Notese que muchas variables tienen las mismas categorías. lo importante es saber si es nominal u ordinal, si es ordinal, entonces saber cómo se debe hacer el one-hot para trabajar con ellas. . Así, cuando llegues a las transformaciones, tienes todo lo que necesitas en un solo lugar y no tienes que volver al diccionario.

Algo así: ![alt text](image.png)

Las ordinales: su orden va al diccionario escalas y su nulo se convierte en 0 en codificar_ordinales.
Las binarias: un mapeo a 0 y 1.
Las nominales: su nulo se rellena con "Ninguno" cuando significa "no tiene", y luego van al one-hot del pipeline.


- Street: nominal binaria -> Grvl Pave	
- Alley: nominal binaria -> Grvl Pave