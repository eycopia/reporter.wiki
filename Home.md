**Reporter** es un generador de reportes de código abierto; con el cual puedes crear fácilmente grillas desde la interfaz gráfica. Reporter esta construido sobre [Codeigniter](codeigniter.com) y el plugin para Jquery, [DataTables](https://datatables.net/) dos conocidas y bien documentadas librerías para poder extender sus funcionalidades sin dificultad.

## Recursos
* [Instalación](https://github.com/eycopia/reporter/wiki/Home#instalaci%C3%B3n)
* [Ejemplos](https://github.com/eycopia/reporter/wiki/Ejemplos)
* [API](https://github.com/eycopia/reporter/wiki/API)

## Instalación
### Método Uno - Recomendado
Debes [descargar](https://github.com/eycopia/reporter/archive/master.zip) o [clonar](https://github.com/eycopia/reporter.git) este repositorio e incluirlo dentro de un proyecto codeigniter version 3.x. Así tenemos que todo el contenido de la carpeta application de este repositorio debe ir dentro de la misma carpeta de tu proyecto codeigniter. 

**Nota:** Debes tener cuidado con reemplazar el archivo [application/config/autoload.php](https://github.com/eycopia/reporter/blob/master/application/config/autoload.php), que esta incluido en el este repositorio; deberias comprobar antes que no estas borrando alguna configuración importante de tu proyecto.

###Instalar las dependencias de Composer
`composer install`
Incluir el autoload de composer en el archivo index.php en la raíz de tu proyecto, así:
`/*
 * --------------------------------------------------------------------
 * LOAD THE BOOTSTRAP FILE
 * --------------------------------------------------------------------
 *
 * And away we go...
 */
require_once __DIR__ . "/vendor/autoload.php";
require_once BASEPATH.'core/CodeIgniter.php';`

###Base de datos
Restaurar en tu base de datos el archivo ReporterExample.php ubicado dentro de la carpeta doc.

 
### Método dos
[Descarga el proyecto funcional](https://drive.google.com/open?id=0B3Z09dwANdmuanAtTFpqUUNnQm8), restaura la [base de datos](https://github.com/eycopia/reporter/blob/master/docs/ReporterExample.sql) y configura el archivo config.php según corresponda.