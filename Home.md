# Comandos terminal

Aquí dejo los comandos de git que usaremos:
 
## 1. Clonar el repositorio entero en nuestra máquina

git clone https://github.com/fmramila/TADGroup7.git

## 2. Trabajar con ramas

**2.1 Crear rama**

git checkout -b nombreRamaNueva

**2.2 Saber en qué rama estoy**

git branch

**2.3 Borrar rama con todo su contenido**

git branch -D nombreRama

## 2. Subir cambios al repositorio:

**2.1 Añadir los nuevos archivos a tu repositorio local**

git add .

**2.2 Guardar todos los cambios en tu repositorio local**

git commit -m"comentario" .

**2.3 Subir los cambios al repositorio de Github global**

git push origin nombreRama

## 3. Bajar cambios hechos en master a tu repositorio local

git pull https://github.com/fmramila/TADGroup7.git
