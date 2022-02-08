# Procesar grandes volumenes de datos con Symfony

## Descripción
Procesar grandes volumenes de información con PHP + Symfony + Doctrine puede resultar en aplicaciones lentas y con resultados imprevisibles.
En este artículo voy a exponer una estrategia de tramiento de grandes volúmenes de información, con algunos controles, sin afectar el rendimiento de la aplicación.

## Pre-requisitos
 - Un proyecto symfony con requerimientos que impliquen procesar grandes volúmenes de datos. Yo tengo un proyecto heredado con symfony 2.8

## La idea
 - La aplicación de gestión de entidades de la IGPJ debe permitir que las asociaciones carguen su listado de socios. 
  - El listado puede contener desde 5 hasta 40.000 socios. 
  - Al momento de subir los socios, controlar si el socio ya existía para esa entidad, si es así, dar de baja la matriculación anterior.
  - Cada socio debe tener un nuevo nro de socio, con una nueva fecha de alta

## La estructura
El trabajo lo vamos a dividir de la siguiente manera:
 - Una clase ReadLargeCSV, que será la encargada de recibir un archivo csv, y devolverlo convertido en array, donde la primera fila del csv debe incluir los nombres de los campos que se van a convertir en los indices de cada registro del array final.
- Un servicio UtilImportacion, con 
    - Un método público receiveFileSocios(), al que se le pasara el archivo csv
    - Un método privado importSocios(), que recibira el archivo y la entidad
    - Este método deberá ser el encargado de llamar al ReadLargeCSV, y una vez obtenido el array de datos, llamar al método processData()
    - Un método privado processData(), al que se le pasaran los datos de los socios y la entidad
    - Los siguientes métodos en el repository:
        - inactivarSocioByDniAndEntidad, que va a recibir una entidad y va devolver los socios de la entidad
        - findUltimoNroSocioByEntidad
        - insertSociosEntidad, que va a recibir los datos necesarios para hacer el trabajo de inserción
 - Una acción en un controller, cargarArchivoSocios que será la que reciba la url, y en función de los datos en la request:
        - Muestre el formulario para cargar el archivo, o
        - Procese el formulario y reciba el busque los socios, genere una nueva instancia del PadronPdfGenerator, recorra el  y devuelva el pdf
archivo.

## La clase ReadLargeCSV
<pre>
<code>
//src/Santafe/StfeBundle/Service/ReadLargeCSV.php


namespace Santafe\StfeBundle\Service;

class ReadLargeCSV{

    public function __construct($filename, $delimiter = ""){
        $this->file = fopen($filename, 'r');
        $this->delimiter = $delimiter;
        $this->iterator = 0;
        $this->header = null;
    }

    public function csvToArray()
    {
        $data = array();
        while (($row = fgetcsv($this->file, 1000, $this->delimiter)) !== false)
        {
            $is_data_ending = false;
            if(!$this->header){
                $this->header = $row;
            }
            else{
                $this->iterator++;
                $data[] = array_combine($this->header, $row);
                if($this->iterator != 0 && $this->iterator % 1000 == 0){
                    $is_data_ending = true;
                    $chunk = $data;
                    $data = array();
                    yield $chunk;
                }
            }
        }
        fclose($this->file);
        if(!$is_data_ending){
            yield $data;
        }
        return;
    }
}
</code>
</pre>
Acá se usa una característica disponible desde php 5.5, que no se usa mucho, la función "YIELD", https://www.php.net/manual/es/language.generators.syntax.php#control-structures.yield
Según la documentación oficial de PHP, "Una función generadora es igual que una función normal, con la diferencia de que en vez de devolver un valor, un generador invoca yield tantas veces como necesita."
Entonces, fgetscsv() tenga datos, yield ira devolviendo los datos, en el medio comprobamos el nro de loop con la variable iterator, para segmentar nuestro bloque de datos de a 1000 registros. Para mas info sobre este tema se puede ver
https://poesiabinaria.net/2017/04/iteradores-generadores-php-deberiamos-utilizar-yield-mas-menudo-ejemplos/

## El servicio UtilImportacion

<pre>
<code>

namespace Santafe\StfeBundle\Service;


use Doctrine\ORM\EntityManagerInterface;
use Santafe\StfeBundle\Entity\EntidadCuotaAnio;
use Santafe\StfeBundle\Entity\EntidadesSocios;
use Symfony\Component\Security\Core\Authentication\Token\Storage\TokenStorage;
use Santafe\StfeBundle\Service\readLargeCSV;


class UtilImportacion
{
    protected $em, $manager, $tokenStorage;

    public function __construct(
        EntityManagerInterface $entityManager,
        TokenStorage $tokenStorage
    )
    {
        $this->em = $entityManager;
        $this->manager = $entityManager->getConnection()->getConfiguration();
        $this->tokenStorage = $tokenStorage;
    }

    /*
     * Recibir el contenido del csv
     * Convertirlo a Array
     * Validarlo y Procesarlo
     *
     */
    public function receiveFileSocios($csvAbsPath, $entidad)
    {

        $resultProcess = $this->importSocios($csvAbsPath, $entidad);

        return $resultProcess;

    }

    private function importSocios($csvAbsPath, $entidad)
    {

        $csv_reader = new \Santafe\StfeBundle\Service\ReadLargeCSV($csvAbsPath, ",");

        $result = 0;

        foreach ($csv_reader->csvToArray() as $data) {

            $result = $this->processData($data, $entidad);
        }

        return $result;

    }

    private function processData($data, $entidad)
    {

        $em = $this->em;

        $entidad_id = $entidad->getId();

        $dnis = array_column($data, 'DNI');

        $inactivarSocios = $em->getRepository('SantafeStfeBundle:EntidadSocio')->inactivarSocioByDniAndEntidad($dnis, $entidad);

        $ultimoNroSocio = $em->getRepository('SantafeStfeBundle:EntidadSocio')->findUltimoNroSocioByEntidad($entidad);

        $insertSocio = $em->getRepository('SantafeStfeBundle:EntidadSocio')->insertSociosEntidad($data, $entidad_id,$ultimoNroSocio);

        return $insertSocio;

    }
}
</code>
</pre>

## El repository
<pre>
<code>
//src/Santafe/StfeBundle/Repository/EntidadSocioRepository.php

public function inactivarSocioByDniAndEntidad($dnis, $entidad){

        $dnis_comas = array_combine(
            array_map(
                function ($v) {return ":dni_{$v}";},
                array_keys($dnis)
            ),
            $dnis
        );

        $sql = "INSERT INTO entidad_estado_socio (socio_id, estado,fecha,observaciones,created)
            SELECT s.id, 'INACTIVO', NOW(),'Baja sistema de socios', NOW()
            FROM  entidad_socio s
            JOIN entidad_estado_socio es1 ON es1.socio_id = s.id 
            WHERE s.dni IN(" . implode(",", array_keys($dnis_comas)) . ") AND s.entidad_id =:entidad AND (es1.estado =:activo OR es1.estado is NULL)";

        $params = array(
                'activo' => 'ACTIVO',
                'entidad' => $entidad->getId()
        );

        foreach ($dnis_comas as $key=>$dnis_coma) {
            $params[$key] = $dnis_coma;
        }

        $em = $this->getEntityManager();
        $stmt = $em->getConnection()->prepare($sql);
        return $stmt->execute($params);
    }
...
public function findUltimoNroSocioByEntidad($entidad) {
        $em = $this->getEntityManager();
        $ultimoNroSocio = $em
            ->createQuery('SELECT COALESCE(MAX(s.nroMatricula),0) FROM SantafeStfeBundle:EntidadSocio s WHERE s.entidad =:entidad')
            ->setParameters([
                'entidad' => $entidad,
            ])
            ->getSingleScalarResult();
        if(!$ultimoNroSocio) {
            $ultimoNroSocio = 0;
        }

        return $ultimoNroSocio;
    }
...
public function insertSociosEntidad($data, $entidad_id, $ultimoNroSocio) {
        $em = $this->getEntityManager();

        $logger = $em->getConnection()->getConfiguration()->getSQLLogger();

        $em->getConnection()->getConfiguration()->setSQLLogger(null);

        $i = 1;

        $sqlInsertSocio = " INSERT INTO entidad_socio (entidad_id, nro_matricula,nombre, apellido,dni,domicilio,fecha_nacimiento,tipo, fecha_ingreso, estado) VALUES ";
        $sqlValuesSocio = "";

        foreach ($data as $row) {
            $nombre = isset($row['NOMBRE']) ? $row['NOMBRE'] : '';
            $apellido = isset($row['APELLIDO']) ? $row['APELLIDO'] : '';
            $domicilio = isset($row['DOMICILIO']) ? $row['DOMICILIO'] : '';
            $dni = isset($row['DNI']) ? $row['DNI'] : '';
            $fechaNacimientoStr = isset($row['FECHA_NACIMIENTO']) ? $row['FECHA_NACIMIENTO'] : '';
            $tipo = isset($row['TIPO']) ? $row['TIPO'] : '';
            $fechaIngresoStr = isset($row['FECHA_INGRESO']) ? $row['FECHA_INGRESO'] : '';

            $fecNac = $this->formatDate($fechaNacimientoStr);

            $fechaIngreso = $this->formatDate($fechaIngresoStr);

            $nuevoNroSocio = $ultimoNroSocio + $i;
            $sqlValuesSocio .= " ($entidad_id,$nuevoNroSocio,'$nombre','$apellido','$dni','$domicilio','$fecNac','$tipo', '$fechaIngreso', 'ACTIVO'),";

            $i++;
        }

        $sqlValuesSocio = substr_replace($sqlValuesSocio, "", -1);

        $sql = $sqlInsertSocio . $sqlValuesSocio . ";";

        $stmt = $em->getConnection()->prepare($sql);
        $stmt->execute();

        $em->getConnection()->getConfiguration()->setSQLLogger($logger);

        return $i;
    }

...

private function formatDate($fechaStr) {
        if (strpos($fechaStr, '/') !== false) {
            $fechaObj = \DateTime::createFromFormat('d/m/Y', $fechaStr);
        } elseif (strpos($fechaStr, '-') !== false) {
            $fechaObj = \DateTime::createFromFormat('d-m-Y', $fechaStr);
        } else {
            $fechaObj = new \DateTime('01-01-2000');
        }

        $fechaReturn = $fechaObj->format('Y-m-d');

        return $fechaReturn;

    }
</code>
</pre>

## El Controller
<pre>
<code>
//src/Santafe/StfeBundle/Controller/Backend/EntidadesSociosController.php
...
   /**
     * Cargar action
     *
     * @Route("/cargar_archivo_socios/{id}", name="entidades_socios_cargar_archivo")
     * @Method({"GET", "POST"})
     *
     * @return \Symfony\Component\HttpFoundation\Response
     */
    public function cargarArchivoSocios(Request $request)
    {

        $em = $this->get('doctrine')->getManager();

        $id = $request->get('id');

        $entidad = $em->getRepository('SantafeStfeBundle:Entidades')->find($id);

        $archivoEntidadSocio = new EntidadSocioArchivo();
        $archivoEntidadSocio->setTipo("socios");

        $form = $this->createForm(new EntidadSocioArchivoType(), $archivoEntidadSocio, array(
            'action' => $this->generateUrl('entidades_socios_cargar_archivo', array('id'=>$id)),
            'method' => 'POST',
        ));

        $form->handleRequest($request);

        if ($form->isValid()) {
            try {

                $archivoEntidadSocio->setEntidad($entidad);
                $archivoEntidadSocio->upload();
                $em->persist($archivoEntidadSocio);
                $em->flush();

                //Leer csv y pasarlo a
                $resultProcess = $this->get('santafe_stfe.util.importacion')->receiveFileSocios($archivoEntidadSocio->getAbsolutePath(), $entidad);

                $this->dataResponse = 'Se guardaron correctamente los cambios '. $resultProcess;
                $this->code = 200;

            } catch (\Doctrine\ORM\ORMException $e) {
                $this->dataResponse = $e->getMessage();
                $this->code = 406;
            } catch (\Doctrine\DBAL\DBALException $e) {
                $this->dataResponse = $e->getMessage();
                $this->code = 407;
            }

            return new JsonResponse($this->dataResponse, $this->code);
        }

        return $this->render('SantafeStfeBundle:EntidadesSocios:cargar_archivo_socios.html.twig', array(
            'entidad' => $entidad,
            'form' => $form->createView()
        ));
    }
...
</code>
</pre>