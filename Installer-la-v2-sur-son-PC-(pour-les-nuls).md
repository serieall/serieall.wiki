## Installer la V2 sur son PC (pour les nuls)

Alors comme ça petit scarabé tu veux nous* aider? 

C'est parti! Installe-toi, prends une Kro** et suis ce tuto. 

*Ce nous n'engage pas le rédacteur de ce tuto.
**Si tu n'aimes pas la Kro, deux cas de figure: où tu es Youk' auquel cas tu n'as pas besoin d'installer la V2. Où tu es Koss et tu t'es perdu.

## Les liens utiles: 

Le site en construction :  
http://dev.journeytotheit.ovh.

Le dashboard : 
https://serieall-v2.framaboard.org

Le git (obiously) : 
https://github.com/Youkoulayley/AveDeux

## Tu veux faire une install depuis windows (parce que t'es un mec bien)

Il va te falloir Wamp et composer : (https://getcomposer.org/download/)


Depuis les dernières versions de wamp, il vaut mieux utiliser des vhost (ce qui sera également plus proche d'une vraie conf serveur). Donc :
- tu clones le repo git dans le dossier www de wamp
-tu ouvres une ligne de commande dans le dossier de Série-All, et tu fais un "composer install", ça ira télécharger les vendors. Il te demanderas surement ou est ton php.exe aussi, normalement dans le dossier wamp tu as un dossier php et c'est dedans.
- tu vas chercher le fichier env.example et tu le met dans le dossier sérieall en le renommant .env puis tu fais la ligne de commande "php artisan key:generate"
- tu modifie ce dossier avec ce qui est marqué en dessous.
- tu vas sur http://localhost
- tu cliques sur "ajouter un vhost"
- tu lui donnes un nom du genre "serieall-dev" (surtout pas serieall.fr, le vhost surcharge ton fichier host, tu n'atteindrais plus serieall.fr autrement)
- tu lui donnes le path vers le dossier où est le code
- tu valides
- tu vas dans les menus wamp et tu fais un refresh dns
- tu vas sur http://serieall-dev (ou autre nom que tu auras donné) et tu vois le site s'afficher (normalement)

Et voila!
En cas d'update, 'composer update' dans le dossier sérieAll

### Fichier .env

APP_ENV=local
APP_DEBUG=true
APP_KEY=SomeRandomString
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=serieall
DB_USERNAME=root
DB_PASSWORD=

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_DRIVER=database

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379