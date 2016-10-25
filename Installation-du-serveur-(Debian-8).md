# Installation du serveur
Il faut installer l'OS debian 8.

Une fois installé, lancez un magique :
`apt-get update`
Puis : 
`apt-get upgrade`

Modifier le mot de passe root : 
`passwd`

Et enfin on change le port ssh : 
`vim /etc/ssh/sshd_config`

Et modifier la ligne : 
`Port 22`
En : 
`Port 12345`

# Installation de ssmtp
`apt-get install ssmtp`