# Cómo añadir datos

**Tu Programa Electoral** muestra las políticas de cada partido tal y como se describen en sus programas electorales, pero para ello necesitamos a gente que las vaya introduciendo en el sistema.

Aunque puede resultar complejo el proceso, la metodología elegida permite actualizar la aplicación rápidamente, con la ventaja añadida de poder trabajar colaborativamente.

Si ya estás familiarizado con github y la creación de pull requests puedes saltar directamente a [[qué datos necesitamos|datos-necesarios]]

## 1.- Regístrate en Github

Entra en [https://github.com/join](https://github.com/join) y crea una cuenta, es gratuito.

## 2.- Haz un fork del proyecto

Accede al repositorio de código del proyecto en [https://github.com/tuprogramaelectoral/tuprogramaelectoral](https://github.com/tuprogramaelectoral/tuprogramaelectoral), en la esquina superior derecha puedes encontrar un botón con el texto _fork_, púlsalo y sigue los pasos que se presentan. Con este paso has creado una copia del proyecto en tu cuenta y podrás hacer todos los cambios que quieras, en los siguientes pasos os describiremos cómo enviar tus cambios al repositorio original.

## 3.- Añade contenido

Accede a la copia que has realizado del repositorio, y navega al fichero que quieres modificar, todos los datos se encuentran en el directorio `data` y están en formato json o markdown. Dale al _botón del lápiz_ y modifica el fichero. Cuando hayas terminado, añade un título, una descripción del cambio que has realizado y marca la opción  _Commit directly to the master branch_ de esta forma añadirás tus cambios a tu repositorio local, continúa editando el fichero de esta forma hasta que estés contento con los cambios. El siguiente paso será enviar los cambios al repositorio original.

## 4.- Mezcla con el repositorio original

Navega a la raiz del repositorio y busca el botón _new pull request_, en el desplegable _base fork_ elige `tuprogramaelectoral/tuprogramaelectoral`, revisa tus cambios y si te convencen pulsa en el botón _create pull request_. Ahora debes revisa el título, escribir un comentario sobre tus cambios, y pulsa el botón _create pull request_.

Tu pull request será revisado por nosotros u otros colaboradores y en caso de ser correcto será mezclado con el repositorio original, no te preocupes por este proceso de revisión ya que básicamente sólo queremos que los datos sean legibles por el sistema y que sean fieles al contenido que representan, de todas formas siempre se podrán añadir comentarios e ir realizando pequeños cambios.

Accede a [[qué datos necesitamos|datos-necesarios]] para saber en qué puedes ayudarnos.
