# Juntitos los dos

Calendario de diciembre para dos. Incluye 19 sorpresas, una cuenta regresiva y una opción para calcular la distancia entre dos dispositivos.

## Abrir el calendario

Descarga [index.html](./index.html) y ábrelo en un navegador con JavaScript. Escribe la clave privada que recibiste por separado. Se admiten los guiones y las minúsculas. Cada carta se abre solo en su fecha según la hora de Colombia.

## Distancia en vivo

Ambos deben tener el calendario en primer plano, acceso a internet y permiso de ubicación. Elijan lados distintos en «Ver distancia en vivo». La conexión usa PeerJS y se detiene al salir. Algunos navegadores requieren que la página se abra por HTTPS.

## Privacidad

La portada es pública. El contenido se descifra en el navegador con la clave compartida. No publiques la clave ni la versión sin cifrar. La restricción por día es parte de la experiencia del calendario. Quien tenga la clave puede descifrar el conjunto completo.

## Mis borradores

Entra por «Mis borradores» en la portada o abre `editor.html` con la clave de edición. Es distinta de la clave del calendario. El editor guarda los textos cifrados en el navegador actual. Para cambiar de dispositivo, descarga la copia privada y recupérala en el otro navegador.

Edita la fecha que quieras y revisa la vista previa. Al pulsar «Marcar como lista», la carta se incluye en la siguiente descarga en lugar de la original. Si vuelves a editarla, el borrador se guarda aparte hasta que actualices la versión lista. Los días en pausa quedan fuera del calendario compartido.

Para publicar cambios, descarga `index.html` del editor. Sustituye solo ese archivo en el repositorio o en la carpeta de publicación de Netlify. Mantén `editor.html` junto a él. Guarda las claves y las copias privadas por separado.
