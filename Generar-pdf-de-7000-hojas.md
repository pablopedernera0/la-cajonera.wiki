# Generar Pdf's de 7000+ hojas con Symfony

## Descripción
Existen distintas alternativas al momento de generar pdf's en symfony, algunas mejores que otras, todas con un nivel de complejidad variable.

Una de las mas comunes es utilizar algún bundle que empaque la generación del pdf de forma mas o menos transparente, tomando el html de la página que genera twig, pasarselo al componente que va a generar el pdf, y con eso se obtiene el pdf final. Luego, gracias  al objeto Response de symfony no queda mas que enviarle el pdf al navegador del usuario.

Pero cuando se trata de generar un pdf con grandes volúmenes de información, la cosa se pone un poco más complicada, dado que por lo general suelen aparecer cuellos de botella que producen un error 500, y a veces ni siquiera tenemos la información de depuración en los logs del servidor porque el que genera el error es el servidor de php y no el framework.

Con la técnica que voy a describir acá se puede generar un pdf de grandes dimensiones (por la cantidad de hojas), no así por el tamano final, la idea es poder generar un padrón de socios de una entidad, el cual puede contener desde 1 hasta más de 90.000

## Pre-requisitos
 - Un proyecto symfony. Yo tengo un proyecto heredado con symfony 2.8

 - Algún bundle que integre la librería FPDF al proyecto, yo utilizo https://github.com/royopa/fpdf-symfony2

   En la página del bundle están las instrucciones de instalación, nada complicado

   composer require royopa/fpdf-symfony2

## La estructura
Con todo instalado y funcionando, vamos a dividir el trabajo de la siguiente manera:
 - Un servicio PadronPdfGenerator que será el encargado de preparar algunos elementos comunes como el Header y el Footer.
 - Un método en un repository, getPadronByEntidad, que va a recibir una entidad y va devolver los socios de la entidad.
 - Una acción en un controller, imprimirPadronAction que será la que reciba la url, busque los socios, genere una nueva instancia del PadronPdfGenerator, recorra el resultado insertando las filas en el pdf, y por último devuelva el pdf al usuario.

### La clase PadronPdfGenerator:
<pre>
  <code>
//src/Santafe/StfeBundle/Utils/PadronPdfGenerator.php

namespace Santafe\StfeBundle\Utils;


class PadronPdfGenerator extends \FPDF
{
    protected $entidad;

    function __construct($orientation='P', $unit='mm', $format='A4', $entidad = '')
    {
        //Call parent constructor
        parent::__construct($orientation,$unit,$format);
        $this->entidad = $entidad;
    }

    // Cabecera de página
    function Header()
    {
        // Logo
        $this->Image('bundles/santafestfe/img/logo-header.png',10,3.5,33);
        // Arial normal 15
        $this->SetFont('Arial','',15);
        // Movernos a la derecha
        //$this->Cell(80);

        $this->SetX(50);
        $this->Cell(0,2,utf8_decode('Inspección General'),0,0,'L');
        $this->SetX(50);
        $this->Cell(0,15,utf8_decode('de Personas Jurídicas'),0,0,'L');

        $this->SetX(110);
        $this->Cell(0,2,'Ministerio de Justicia y',0,0,'L');
        $this->SetX(110);
        $this->Cell(0,15,'Derechos Humanos',0,0,'L');

        // Arial normal 15
        $this->SetFont('Arial','B',20);
        $this->SetX(180);
        $this->Cell(0,13,utf8_decode('Padrón de socios'),0,0,'L');

        $this->Ln(20);
        // Título
        // Arial normal 15
        $this->SetFont('Arial','',15);
        $this->SetX(10);
        $this->Cell(0,10,utf8_decode($this->entidad),0,1,'L');
        // Salto de línea

        $cols = array(
            array(
                'w' => 15,
                'text' =>'Nro'),
            array(
                'w' => 100,
            'text'=>'Nombre'),
            array(
                'w' => 60,
            'text' =>'Documento'),
            array(
                'w' => 40,
            'text' => 'Categoría'),
            array(
                'w' => 30,
            'text' => 'Estado'),
            array(
                'w' => 10,
            'text' => '#')
        );
        foreach($cols as $col) {
            $this->Cell($col['w'],10,utf8_decode($col['text']),1,0,'C');
        }
        $this->Ln();
    }


    function Footer()
    {
        //Fecha
        $now = date_create()->format('Y-m-d H:i:s');

        // Posición: a 1,5 cm del final
        $this->SetY(-15);
        // Arial italic 8
        $this->SetFont('Arial','I',8);
        // Sectorial
        $this->Cell(0,10,utf8_decode('Sectorial de Informática, Ministerio de Justicia y Derechos Humanos'),0,0,'L');
        // Número de página
        $this->SetX(50);
        $this->Cell(0,10,utf8_decode('Página ').$this->PageNo().'/{nb}',0,0,'C');
        //Fecha de impresion
        $this->Cell(0,10,'Impreso:  '.$now,0,0,'R');
    }

}
  </code>
</pre>

### El método getPadronByEntidad
<pre>
<code>
//src/Santafe/StfeBundle/Repository/EntidadSocioRepository.php
public function getPadronByEntidad($entidad)
    {
        $em = $this->getEntityManager();

        $pdo = $em->getConnection()->getWrappedConnection();

        $pdo->setAttribute(\PDO::MYSQL_ATTR_USE_BUFFERED_QUERY, false);

        $params = array(
            'entidad' => $entidad,
        );

        $sql = "SELECT s.nro_matricula as NroMatricula, 
                       CONCAT(s.nombre,' ', s.apellido) as Nombre,
                       s.dni as Dni, 
                       s.tipo as Tipo, 
                       s.estado as Estado 
                FROM entidad_socio s 
                WHERE s.entidad_id =:entidad ";

        $rsm = new ResultSetMapping();
        $rsm
            ->addScalarResult('Id', 'Id')
            ->addScalarResult('NroMatricula', 'NroMatricula')
            ->addScalarResult('Nombre', 'Nombre')
            ->addScalarResult('Dni', 'Dni')
            ->addScalarResult('Tipo', 'Tipo')
            ->addScalarResult('Estado', 'Estado')
        ;

        $result = $em->createNativeQuery($sql,$rsm)->setParameters($params);

        return $result;
    }
</code>
</pre>

### La acción en el controller
<pre>
<code>
   /**
     * Imprime los datos de socios de una entidad en formato pdf
     *
     * @Route("/imprimir_padron/{id}", name="entidades_socios_imprimir_padron")
     * @Method("GET")
     *
     * @param $id
     */
    public function imprimirPadronAction($id)
    {

        $em = $this->getDoctrine()->getManager();

        $entidad = $em->getRepository('SantafeStfeBundle:Entidades')->find($id);

        $querySociosEntidad = $em->getRepository('SantafeStfeBundle:EntidadSocio')->getPadronByEntidad($id);

        $iterable = $querySociosEntidad->iterate();

        $pdf = new PadronPdfGenerator('P','mm','A4',$entidad->getNombre());

        $pdf->AliasNbPages();
        $pdf->AddPage('0');
        $pdf->SetFont('Arial','',10);

        foreach($iterable as $key => $socioArr){

            $socio = $socioArr[$key];

            $pdf->Cell(15,10,utf8_decode($socio["NroMatricula"]),1,0,'L');
            $pdf->Cell(100,10,utf8_decode($socio["Nombre"]),"B",0,'L');
            $pdf->Cell(60,10,utf8_decode($socio["Dni"]),1,0,'L');
            $pdf->Cell(40,10,utf8_decode($socio["Tipo"]),"B",0,'L');
            $pdf->Cell(30,10,utf8_decode($socio["Estado"]),"LB",0,'L');
            $pdf->Cell(10,10," ",1,1);
            unset($socio);
            unset($socioArr);
            $em->clear();
        }

        return new Response($pdf->Output('','Padron_'.$entidad->getId().'.pdf', false), 200, array(
            'Content-Type' => 'application/pdf'));
    }
</code>
</pre>

Lo único a tener en cuenta en esta acción es la utilización del método iterate, https://www.doctrine-project.org/projects/doctrine-orm/en/2.4/reference/batch-processing.html#iterating-large-results-for-data-processing,
<pre><codde>$iterable = $querySociosEntidad->iterate();</code></pre>, que está disponible en todos los objetos que se recuperan vía doctrine, y que nos permite recorrer un grupo de registros sin desperdiciar memoria.

Un detalle más, por restricciones de memoria del servidor donde este proyecto se va a ejecutar (128M) dentro del bucle que recorre los resultados, una vez que los mismos fueron agregados al pdf, se liberan de memoria con unset()