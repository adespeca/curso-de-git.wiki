comandos git

1. git --help
git init  -> crea el repositorio local
git --help commit

git config --global user.name "nombre usuario"
git config --global user.email "correo"
git config --global -e      ->   para ver la configuración global
-> para salir de la configuración se oplime ESC -> q! no guarda wq! -> guarda y sale inmediatamente
git status  -> ver el estado de los achivos del repositorio (ver modificaciones)
git add .   -> añade todos los archivos al grupo de archivos que hace seguimiento el repo (enviar al stage para hacer commit, tambien se puede hacer por achivo)
git reset "archivo"    ->  ayuda a quitar de la lista el archivo seleccionado
git commit -m "mensaje"   -> es para hacer el commit y ponerlo un comentario
git log   -> permite ver el log de la rama
git config core.autocrlf true  -> pasa true la variable del interprete de caracteres
git checkout -- .     - >  deja el proyecto como estaba en el ultimo commit
git checkout -- [nombre de archivo]   -> devuelve un unico archivo al estado del ultimo commit
git branch  -> indica en que rama estoy actualmente
git branch -m master main    ->  para cambiar el nombre de una rama en este caso se cambia el nombre de la rama master a main  ( configuración para el nombre de la rama en global  ->  git config --global init.defaultBranch main)
git commit -am "readme updated"  -> un git add y un git commit en un solo comando
git add *.html  -> añade solo los archivos que tienen determinada extensión
git add html/*.html  -> añade solo los archivos que tienen determinada extensión en una carpeta determinada
-- si se añade una carpeta vacía al stage, no se ve con el "git status" se puede crear un archivo .gitkeep -> hace que la carpeta se vea y no sea ignorada por git
git config --global alias.s "status --short"   -> comando para crear un alias, en este caso el alis de "s" para "status --short", el alias se asigna despues de la palabra alias. seguido del comando
git log --oneline  -> resumen del log con los short hashes

git diff  -> para ver la diferecia o cambio en archivos modificados (M)
git diff --staged  -> el historico de diferencias de un archivo en el stage

*Modificar commits
git commit --amend   -> es para editar el ultimo commit añadido desde el editor cambio de nombre
git reset --soft HEAD^  o el hash del comit c99ce6b ->  "cambio de nombre pero deja el ultimo commit en M - modificado para añadir los cambios" -> mantiene cambios -> --soft

git reset --mixed 2df0175  -> deja modificar los archivos que se añadieron en los comit posteriores

git reset --hard 2df0175 ->Borra todo desde ese commit en adelante o restaura todo un ponto en especifico si se borró
git reset --hard   -> sin hash es parecido a hacer "git checkout -- ." 
git reflog -> muestro todos los cambios en el tiempo, aún de commits que ya se borraron

Soft
    "Elimina" los commits posteriores al commit al que estas haciendo el reset
    Conserva los cambios en el stage area
    Conserva los cambios que tengas en tus archivos (working directory)
Mixed
    "Elimina" los commits posteriores al commit al que estas haciendo el reset
    Deshace los cambios en el stage area
    Conserva los cambios que tengas en tus archivos (working directory)

Hard
    "Elimina" los commits posteriores al commit al que estas haciendo el reset
    Deshace los cambios en el stage area
    Deshace los cambios que tengas en tus archivos (working directory)

*renombrar archivo
git mv [nombre actual] [Nombre Nuevo]  -> cambiar nombre de archivo, pero sigue estando en el stage

*borrar archivos
git rm [nombre de archivo a borrar]  -> borrar archivo

*Ramas

git branch [nombre de la rama] -> así se crea una rama
git checkout [nombre de la rama]  -> así nos movemos entre ramas, la idea estrabajar una rama por feature nuevo.

*merge de ramas

git merge [nombre de la rama]  -> así se hace merge entre ramas - la idea es estar parado en la rama que debe recibir los cambos, ya se de una rama feature a master, por ejemplo, si se cre un feature x y hay cambios que no tiene master y se desena pasar, primero se debe mover a la rama master y luego hacer al merge de la rama feature. 

*Borrar ramas despues de los merge
git branch -d [nombre de la rama]  -> así se borran las ramas
(se puede hacer "git merge [nombre de la rama]  -f " para forzar el merge si hay commits que no van a pasarse, esto cuando hay diferencias entre las dos ramas o si hay commits que no se pasaron)

*Merge - union automatica
git checkout -b [nombre de la rama] ->  se crea la rama y se mueve automaticamente a esa rama  

*Tags

git tag -a v1.0.0 -m "prueba de mi primer tag"   -> se pueden poner tags para indicar la versión, con este comando se pone sobre el commit actual el -m es para añadir un mensaje si no se pone se habre un entorno para ponerlo de formamanual

git tag -a v0.0.1 4e6027b

git tag -d [nombre de tag]  -> borra el tag

git show [v0.0.1] -> muestra los detalles del tag 

*stash

git stash -> guarda los cambios despues del ultimo commit para mirarlos posteriormente
git stash list   -> se puede ver la lista de stash en el repo
git stash pop  -> borra el ultimo stash y baja el cambio y restaura el repo al stash
 
*Stash avanzado
git stash clear  -> borra todos los stash y no restaura valores del stash
git stash apply "stash@{2}"   ->restaura un stash en particular usando el hash del stash
git stash drop "stash@{0}"  -> borrar un Stash con el hash git stash drop "stash@{0}" = git stash drop --> borra el ultimo stash
git stash show "stash@{0}" -> muestra el detalle del cambio en el stash
git stash save "nombre del stash" -> se guarda el stash con un nombre

git stash list 

*Rebase

git rebase -i HEAD~3   -> pára activar el rebase interactivo, tambien se puede usar el hash de un commit en especifico (para ordenar commits, corregir mensajes en los commits, unir commits y separar commits)

PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> git checkout rama-misiones-completadas
Switched to branch 'rama-misiones-completadas'
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> git rebase master
Successfully rebased and updated refs/heads/rama-misiones-completadas.
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> git checkout master
Switched to branch 'master'
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> git merge rama-misiones-completadas
Updating 158ba9e..b13b0c3
Fast-forward
 misiones-completadas.md | 4 ++++
 1 file changed, 4 insertions(+)
 create mode 100644 misiones-completadas.md
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> git branch -d rama-misiones-completadas
Deleted branch rama-misiones-completadas (was b13b0c3).
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> 
------rebase interectivo -> (git rebase -i HEAD~4) - seabre menú con varias opciones en este caso se realizó un squash
[detached HEAD fb71bd8] Actualizamos dos misiones completadas al momento
 Author: Strider <fernando.herrera85@gmail.com>
 Date: Fri Jun 23 15:44:41 2017 -0600
 2 files changed, 5 insertions(+), 1 deletion(-)
Successfully rebased and updated refs/heads/master.
PS C:\Users\usuario\Desktop\git curso\08-demo-rebase> 

-una vez se hace el edit interactivo, se debe ejecutar el "git reset HEAD^" restaura el punto antes de hacer el ultimo commit, lo que permite crear otro u otros commit para remplazar el commit a editar 


*Repo remoto

Luego de crear el repo si ya se tiene un fichero adelantado se debe ejecutar los siguientes comandos
git remote add origin https://github.com/adespeca/Liga-de-la-justicia.git
git branch -M  "main"
git push -u origin "main"   -> deja una rama por defecto y la toma como origen

git push --tags   -> cargar todos los tags al repo central

*git pull origin main  -> es para traer los cambios de una rama en concreto, se puede usar solo "git pull"  si ya hay una rama por defecto -- con git remote -v -> se puede ver el origen que está configurado
----> en algunos casos pide setear la configuración de como desaemos que se hagan los pull, git nos da varias opciones, pregereiblemente dejar por defecto "git config --global pull.ff only" -> esto hace referencia a que solo va ha aceptar pull que generen el fast forward o abrira una sección de solución de conflictos

*git clone [url de repo]  -> es para clonar un proyecto y mantener el repo -> si se descarga de otra forma se pierde el repo de git y el historial


*git config pull.rebase true   -> ayuda a configurar un rebase siempre que hayan conflictos, en la versión de windows 2.28 que tengo actualmente no fue requerido ya que git lo hizo de forma automática