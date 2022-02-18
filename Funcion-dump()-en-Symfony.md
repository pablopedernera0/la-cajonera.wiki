## La función dump()
<p>Symfony nos provee una muy buena herramienta para debuggear en el entorno de desarrollo mientras vamos codificando, la función dump(), a la cual se le puede pasar un string, array o un objeto</p>
<p>El problema lo tenemos al pasar a producción, dado que la función dump() sólo está disponible en el entorno de desarrollo</p>
<p>Hay varias alternativas para darle solución a este tema:<br />
<ul>
<li>No dejar ningún dump() en el código en el entorno de producción: la mejor solución</li>
<li>Incluir una función dump() vacía en el controlador frontal app.php:
<pre>
<code>
function dump() {
    return;
}
</code>
</pre>
</li>
<li>Implementar un servicio</li>
</ul>
## El servicio
<p>Una opción sería hacer un servicio al que se le pueda preguntar si estamos en el entorno de desarrollo, y en ese caso tendremos acceso a la función dump() <br />
<pre>
<code>
//EnvServiceClass
class EnvServiceClass
{
    private $env;

    public function __construct($env)
    {
        $this->env = $env;
    }

    /**
     * Retorna TRUE cuando no es Produccion
     * @return boolean
     */
    public function isDebug(){

        if ($this->env == "dev"){
            return true;
        }else{
            return false;
        }
    }
}
</code>
</pre>
</p>
<p>Luego en el controlador se puede hacer <br />
<pre>
<code>
if($this->get('env.service')->isDebug()){
            dump($laVariable);
        }
</code>
</pre>
</p>
<p>Otra forma podría ser hacer una función dumpi(), que pregunte si estamos en el entorno de desarrolo, si es así llama a la función dump(), y sino simplemente hace un return y la aplicación sigue el flujo normal de ejecución<br />
<pre>
<code>
//Controller
$this->get('env.service')->dumpi('hola pablo por dumpi');

//EnvServiceClass
public function dumpi($object){

        if ($this->env == "dev"){
            dump($object);
        }else{
            return;
        }
    }
</code>
</pre>