**[BotExia](Home) > [Modules](Modules) > Msg**

Envoyer des messages Discord enrichis. Msg est un module statique, il possede quelques methodes de preformatage de messages Discord. Il facilite lamise en forme et l'envoi groupe vers plusieurs destinataires.

## Methodes

### Log.info

Envoie un message log avec le style INFO. Il est prefixe du code couleur bleu.

#### Synopsis

`Log.info(msg, append = "");`

Type | Valeur | Description
------------ | ------------- | -------------
@param | [str] msg | Texte principal du message
@param | [str] append | Texte secondaire du message
@return | [void] | 

***

### Log.success

Envoie un message log avec le style SUCCESS. Il est prefixe du code couleur vert.

#### Synopsis

`Log.success(msg, append = "");`

Type | Valeur | Description
------------ | ------------- | -------------
@param | [str] msg | Texte principal du message
@param | [str] append | Texte secondaire du message
@return | [void] | 

***

### Log.warning

Envoie un message log avec le style WARNING. Il est prefixe du code couleur orange.

#### Synopsis

`Log.warning(msg, append = "");`

Type | Valeur | Description
------------ | ------------- | -------------
@param | [str] msg | Texte principal du message
@param | [str] append | Texte secondaire du message
@return | [void] | 

***

### Log.error

Envoie un message log avec le style ERROR. Il est prefixe du code couleur rouge.

#### Synopsis

`Log.error(msg, append = "");`

Type | Valeur | Description
------------ | ------------- | -------------
@param | [str] msg | Texte principal du message
@param | [str] append | Texte secondaire du message
@return | [void] | 

***

### Log.format

Envoie un message avec un format defini manuellement. Vous pouvez definir

#### Synopsis

`Log.format(format, type = "log");`

Type | Valeur | Description
------------ | ------------- | -------------
@param | [str] format | Texte du message mis en forme
@param | [str] type | Type de log de sortie (log/error)
@return | [void] | 

## Format des messages

Le formatage des messages se fait tres facilement grace au module NPM [Colors](https://www.npmjs.com/package/colors). La doc est claire et les procedes tout aussi simples et intuitifs. Vous pourrez creer vos propres messages de log avec une mise en forme bien specifique.

N'hesitez pas a jeter un oeil au code source du module **Log** pour voir l'implementation des methodes preformatees et vous faire une idee en voyant des cas pratiques d'utilisation.