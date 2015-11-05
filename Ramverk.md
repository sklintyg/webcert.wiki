Webklienten i webcert är baserad på ramverken

* angularjs (1.2.27)
* angular-ui-bootstrap (0.11.2)
* angular-ui-router (0.2.13)
* bootstrap (3.1.1)
* jquery (1.9.0)
* momentjs (2.7.0)

Beroendet till dessa hanteras som övriga mavendependencies via [webjars](webjars) och deras källkod är därför inte incheckade i projekten.

I [byggprocessen](Byggprocess) används flera verktyg ur NodeJS ekosystemet såsom Grunt, Karma, Protractor mm. Dessa laddas ner och installeras av maven under bygget och behövs alltså inte installeras för att bygga och starta systemet. 
