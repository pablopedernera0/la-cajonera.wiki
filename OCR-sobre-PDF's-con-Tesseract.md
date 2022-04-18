## Instrucciones para implementar OCR de documentos pdf en Ubuntu  / Debian, con Php y Symfony
(Basado en la excelente librería https://github.com/thiagoalessio/tesseract-ocr-for-php)
(https://parzibyte.me/blog/2019/05/18/instalar-tesseract-ocr-idioma-espanol-ubuntu/)

<p>La idea es tener un comando que procese los archivos asociados pdf a una entidad, y efectue un reconocimiento óptico de caracteres sobre el contenido de cada pdf. El texto obtenido puede ser guardado en una tabla de la base de datos, hacerle algunas comprobaciones, etc.</p>
<p>En este caso se va a buscar el nombre de la entidad para ver si la asociación entre la entidad y el pdf es la correcta</p>

1. Se instalan algunas dependencias y librerías necesarias

* sudo apt install tesseract-ocr
* composer require thiagoalessio/tesseract_ocr
* comprobar que tesseract se instalo correctamente:
<pre>
tesseract -v

tesseract 3.04.01
 leptonica-1.74.1
  libgif 5.1.4 : libjpeg 6b (libjpeg-turbo 1.5.1) : libpng 1.6.28 : libtiff 4.0.8 : zlib 1.2.8 : libwebp 0.5.2 : libopenjp2 2.1.2
</pre>
* instalar soporte para idioma español:
<pre>
apt-get install tesseract-ocr-spa -y
</pre>

2. Preparamos el comando Symfony

<code>

namespace Santafe\StfeBundle\Command;

use Symfony\Bundle\FrameworkBundle\Command\ContainerAwareCommand;

use Symfony\Component\Console\Input\InputInterface;

use Symfony\Component\Console\Output\OutputInterface;

use thiagoalessio\TesseractOCR\TesseractOCR;

class ControlaEscaneoCommand extends ContainerAwareCommand

{

    protected function configure() {
        $this
            ->setName('stfe:controla:scaneo')
            ->setDescription('Controla los archivos scaneados y las entidades.')
            ->setHelp('Controla los archivos scaneados y las entidades.')
        ;
    }

    protected function execute(InputInterface $input, OutputInterface $output) {

        set_time_limit(0);

        ini_set('memory_limit', '-1');

        $output->writeln([
            'Controlando entidades con nuevo upload',
            '===================================',
            ''
        ]);

        //Buscar observaciones para controlar - count
        $countEntidadesObservacionesControlar = 28601;
        for ($i = 1; $i <= $countEntidadesObservacionesControlar; $i++) {
            $em = $this->getContainer()->get('doctrine.orm.entity_manager');
            $nuevoUploadService = $this->getContainer()->get('santafe_stfe.nuevo.upload');

            $observacion = $em->getRepository('SantafeStfeBundle:Observaciones')->getControl(null,1);

            $archivo = $nuevoUploadService->getPathForDownload($observacion);

            $entidad = $observacion->getEntidad();
            $output->write('Examinando la entidad ' . $entidad->getId());

            $control = false;
            if($archivo){
                $output->writeln('Controlando scaneo ');

                $control = $this->controlaScaneo($archivo, $entidad->getNombre());

            }
            $output->writeln('Se proceso la '.$entidad->getNombre());

            $observacion->setControl(true)->setRevisar($control);
            $em->flush($observacion);
            $em->detach($observacion);
            $em->clear();

        }
    }

    private function controlaScaneo($archivo, $nombreEntidad)
    {
        $return = true;

        try{
            $im = new \Imagick($archivo);
            $noOfPagesInPDF = $im->getNumberImages();


            if ($noOfPagesInPDF) {

                for ($i = 0; $i < $noOfPagesInPDF; $i++) {

                    $url = $archivo.'[' . $i . ']';

                    $filename = "/var/www/html/web/tmp/0.png";

                    $image = new \Imagick($url);

                    $image->setResolution(300, 300);
                    $image->setImageFormat('png');
                    file_put_contents($filename, $image);

                    $texto = (new TesseractOCR($filename))

                        ->lang('eng')

                        ->run();

                    if (stripos(strtolower($texto), $nombreEntidad) !== false) {
                        $return = false;
                    }
                }
            }

        }catch (\Exception $e){
            //fallo
            return $return;
        }

        return $return;
    }
}
</code>

<p>Una posible mejora podría ser mover la lógica de comprobación hacia un servicio, de modo de poder ejecutar el ocr desde otro lugar de la aplicación</p>
<p>También podría ser posible guardar la salida del texto en una tabla de la base de datos, de modo que el texto se pueda utilizar en futuras búsquedas sin tanto esfuerzo de parte del sistema</p>
