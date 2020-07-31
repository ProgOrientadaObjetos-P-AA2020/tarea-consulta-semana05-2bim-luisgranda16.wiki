## JUnit
### ¿Qué es y para que sirve JUnit?
JUnit es un conjunto de clases que permite realizar la ejecución de clases Java de manera controlada, para poder evaluar si el funcionamiento de cada uno de los métodos de la clase se comporta como se espera. Es decir, en función de algún valor de entrada se evalúa el valor de retorno esperado; si la clase cumple con la especificación, entonces JUnit devolverá que el método de la clase pasó exitosamente la prueba; en caso de que el valor esperado sea diferente al que regresó el método durante la ejecución, JUnit devolverá un fallo en el método correspondiente.

paquetes a utilizar: "import junit.framework.TestCase;"---"import org.junit.Test;"

-Aserciones del Paquete:
assertTrue(expresión): comprueba que expresión evalúe a true

assertFalse(expresión): comprueba que expresión evalúe a false

assertEquals(esperado,real): comprueba que esperado sea igual a real

assertNull(objeto): comprueba que objeto sea null

assertNotNull(objeto): comprueba que objeto no sea null

assertSame(objeto_esperado,objeto_real): comprueba que objeto esperado y objeto real sean el mismo objeto

assertNotSame(objeto_esperado,objeto_real): comprueba que objeto esperado no sea el mismo objeto que objeto real

fail(): hace que el test termine con fallo

### Implementación de los casos de prueba

public class EmpleadoBRTest {

  @Test

  public void testCalculaSalarioBruto1() {

    float resultadoReal = EmpleadoBR.calculaSalarioBruto(

                           TipoEmpleado.vendedor, 2000.0f, 8.0f);

    float resultadoEsperado = 1360.0f;

    assertEquals(resultadoEsperado, resultadoReal, 0.01);

  }
     

  @Test

  public void testCalculaSalarioBruto2() {

    float resultadoReal = EmpleadoBR.calculaSalarioBruto(

                           TipoEmpleado.vendedor, 1500.0f, 3.0f);

    float resultadoEsperado = 1260.0f;

    assertEquals(resultadoEsperado, resultadoReal, 0.01);

  }

 
  @Test

  public void testCalculaSalarioNeto1() {

    float resultadoReal = EmpleadoBR.calculaSalarioNeto(2000.0f);

    float resultadoEsperado = 1640.0f;

    assertEquals(resultadoEsperado, resultadoReal, 0.01);

  }

 
  @Test

  public void testCalculaSalarioNeto2() {

    float resultadoReal = EmpleadoBR.calculaSalarioNeto(1500.0f);

    float resultadoEsperado = 1230.0f;

    assertEquals(resultadoEsperado, resultadoReal, 0.01);

  }

}


### Pruebas con base de datos

public class EmpleadoBO {

  public float getSalarioBruto(int idEmpleado) throws BOException {

 
    IEmpleadoDAO edao = getEmpleadoDAO();

    EmpleadoBR ebr = new EmpleadoBR();

         
    try {

      EmpleadoTO empleado = edao.getEmpleado(idEmpleado);

      if(empleado==null) {

        throw new BOException("El usuario no existe");

      }
             
      return ebr.calculaSalarioBruto(empleado.getTipo(), 

              empleado.getVentasMes(), empleado.getHorasExtra());

    } catch (DAOException e) {

      throw new BOException("Error al obtener el salario bruto", e);

    } catch(BRException e) {

      throw new BOException("Error al calcular el salario bruto", e); 
    }
  }
 
  IEmpleadoDAO getEmpleadoDAO() {

    IEmpleadoDAO edao = new JDBCEmpleadoDAO();

    return edao;
  }
}


### Suites de pruebas
import org.junit.*;

import org.junit.runner.*;

import org.junit.runners.Suite;

import org.junit.runners.Suite.SuiteClasses;

 
@RunWith(Suite.class)

@SuiteClasses( { EmpleadoBRTest.class, EmpleadoBOTest.class })

public class MiSuite {}

### Actualmente existen 2 versiones claramente diferenciadas dentro de jUnit:
### jUnit 3.x
Para crear una clase de test tendremos que heredar de TestCase de jUnit, con esta herencia estamos indicando que se trata de una clase de test.

import junit.framework.TestCase
...
public class TestPrincipal extends TestCase {
   ...
}

### jUnit 4.x
Como ya hemos comentado antes, la principal diferencia con la versión 3.x es la inclusión de anotaciones. De esta manera para crear una clase de test nos servirá cualquier clase.

Para crear un test dentro de una clase solo le añadimos la anotación “@test”, ahora ya no es necesario que el nombre del método tenga una nomenclatura concreta.

Además de las funciones setUp y tearDown comentadas en la versión 3.x han añadido 2 más que se ejecutarán una sola vez al inicio de los test “setUpClass” y una sola vez al finalizar todos los test “tearDownClass”.

