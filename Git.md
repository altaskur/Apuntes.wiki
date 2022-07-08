// identidad de la persona a nivel local
git config user.name "nombre de usuario"
git config user.email "email"

// Inicio del repo
git init 

// Renombrado de rama
git branch -m 

// Cambias entre ramas existentes
git checkout "nombreRama"

// Creas una rama a partir de la rama actual
git checkout -b "nombreRama"

// Comprueba el estado
git status

untraked = Nuevos archivos
staged = Preparado para el commit

// añadir archivos
git add "archivo" o no

// crear un comit
git commit 
git commit -m "Titulo" 

// mostrar los comits
git log
git log -n "numero de commits"

// Trabajar con los remotos
git remote
git remote add

// Subir los cambios a la rama remota
git push 
git push "remoto" "rama"

// vincula el push al remoto
git push -u "remoto" "rama"

// clonar proyectos
git clone "url" "ruta"

// traerse los cambios de la misma rama
// no notifica los conflictos
git pull

// traerse los cambios de otra rama
// notifica los conflictos
git merge

// eliminar commits del log
git rebase -i "hash del commit padre" 

// "abortar operación"
git rebase --abort

# Ramas
## main
## dev
## 
