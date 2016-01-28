# Documentation [FR]

## Introduction

Le but de ce plugin nagios est de télécharger une page web avec tout ses liens ( interne ).

Un processus fils est créé par ressource et toutes sont téléchargées en parallèle.

Fonctionalités:

 * Petit script Ruby, facile à comprendre et modifier
 * http/https
 * Utilisation de la lib hpricot pour parser le html
 * Multi-threads
 * Recherche de mot clef
 * Suit les redirections
 * Télécharge tous les liens de la page ou juste le HTML

## Dépendances
 * Testé avec Ruby
   * 1.8.7
   * 1.9.2
   * 2.1.8
   * 2.2.4

 * [hpricot](http://wiki.github.com/why/hpricot)
 * [optiflag](http://optiflag.rubyforge.org)

## Usage
```
$ ./check_webpage.rb -h

Help for commands:
  -h          (Optional, takes 0 arguments)
                  Help
  -v          (Optional, takes 0 arguments)
                  verbose
  -vv         (Optional, takes 0 arguments)
                  more verbose !
  -e          (Optional, takes 0 arguments)
                  extended mode, see the documentation
  -H          (Optional, takes 0 arguments)
                  --span-hosts, download from other hosts
  -c          (Optional, takes 1 argument)
                  --critical, default 60,  Critical time (s)
  -w          (Optional, takes 1 argument)
                  --warn, default 5,  warn time (s)
  -w2         (Optional, takes 1 argument)
                  --warn2, default 10,  warn2 time (s), use with '-e'
  -k          (Optional, takes 1 argument)
                  --key, check for keyword
  -z          (Optional, takes 0 arguments)
                  --gzip, add gzip,deflate to http headers
  -n          (Optional, takes 0 arguments)
                  --no-inner-links, do not dl inner links, get only the html
  -a          (Optional, takes 1 argument)
                  --auth user:password
  -p          (Optional, takes 1 argument)
                  --post param=data, use post request with data for the main page
  -u          (Required, takes 1 argument)
                  --url, absolute: [http://www.google.com]
  -P          (Optional, takes 1 argument)
                  --proxy, proxy address host[:port]
  -Pu         (Optional, takes 1 argument)
                  --proxy-user, proxy username
  -Pp         (Optional, takes 1 argument)
                  --proxy-pass, proxy password
```

 * `-c` Critical status time. Si tous ou un seul élément est plus lent que ce temps, un status critique sera retourné.
 * `-e` Mode étendu - utilise le statut 'unknow' comme un deuxième niveau de warning. A utiliser en connaissance de cause ...
 
Ne pas configurer le mode verbeux dans nagios ...

Pour utiliser dans nagios:

```
define command{
  command_name  check-webpage
  command_line  $USER1$/check_webpage.rb -u $ARG1$
}
```

## Exemples

### usage standard

```
$ ./check_webpage.rb -u http://www.google.com
OK - 15ko, 2 files, 0.74s
```

### Verbeux

```
$ ./check_webpage.rb -v -u http://www.google.com

 * Get main page: http://www.google.com/
   -> 302, main page is now: http://www.google.fr/
[200] OK s(6691) t(2.611563)

 * downloading inner links (1) ...
[200] OK /intl/fr_fr/images/logo.gif -> s(8866o) t(0.72s)

 * results
Inner links count: 1
Inner links dl cumulated time: 0.72s
Total time: 3.33s
Total size: 15ko

OK - 15ko, 2 files, 3.33s
```

### Plus verbeux

```
$ ./check_webpage.rb -vv -u http://www.google.com

 * ARGS: c=60 w=5 e=0 w2=10 u=http://www.google.com

 * Get main page: http://www.google.com/
   -> 302, main page is now: http://www.google.fr/
[200] OK s(6697) t(0.251305)

 * parsing results (1) ...
http://www.google.fr/intl/fr_fr/images/logo.gif -> add

 * remove duplicated links: 1 -> 1

 * downloading inner links (1) ...
[200] OK /intl/fr_fr/images/logo.gif -> s(8866o) t(0.09s)

 * results
Inner links count: 1
Inner links dl cumulated time: 0.09s
Total time: 0.35s
Total size: 15ko

OK - 15ko, 2 files, 0.35s
```
