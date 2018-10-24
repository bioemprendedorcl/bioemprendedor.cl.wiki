Muchos se preguntarán porque al parecer este sitio funciona de forma extraña y no en base al archiconocido [Wordpress](https://wordpress.org/). La respuesta es si, no utilizamos Wordpress ni ningún otro CMS porque queríamos un enfoque distinto, donde se utilizarán herramientas de desarrollo de software que hoy están muy desarrolladas y que pueden impactar de forma muy positiva en otras industrias e iniciativas. Además, el concepto _open source_ nos gustó mucho para plantear un blog donde la colaboración es lo que más buscamos.

Dado lo anterior, nuestro sitio funciona en base a [Jekyll](https://jekyllrb.com/) el que es un generador de contenido estático tomando archivos de texto como base. Esto ayuda a que el sitio sea mas eficiente y flexible, lo que para nosotros en una ventaja al 100%.

# Flujo de desarrollo

1. Se escriben los archivos de texto utilizando Markdown en local.
2. Las imágenes se suben a _B2_ y se transfieren automáticamente a _Cloudinary_. También se pueden subir directamente a _Cloudinary_.
2. Se revisa el contenido y si está OK se realiza el _commit_ al repositorio local.
3. Se sincroniza el repositorio local al repositorio remoto oficial en _Github_ mediante Git.
4. El _commit_ gatilla el desarrollo continuo de _Netlify_ para comenzar la construcción del sitio mediante Jekyll.
5. Al terminar la construcción, el sitio en HTML puro se transfiere y publica en el CDN de Netlify.