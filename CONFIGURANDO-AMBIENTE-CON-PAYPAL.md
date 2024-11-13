# 7. CREACIÓN DE UNA CUENTA PAYPAL EN SANDBOX (MODO PRUEBAS)

1. Ingresaremos al sitio de **[PayPal for developers](https://developer.paypal.com/home/)**

2. Creamos una cuenta de acceso

3. Vamos a Testing Tools y despues a Sandbox Accounts

4. Create account de tipo Business, esta cuenta nos ayudara a recibir los pagos. 

5. Ahora creamos una cuenta tipo Personal, esta cuenta nos ayudara a enviar los pagos. 

6. Siguiente paso, creamos una aplicación que asociaremos a la cuenta de tipo Bussines

7. Le colocamos un nombre particular

8. Seleccionamos tipo Merchant 

_Si tienes una tienda en línea que acepta pagos directamente de los clientes, usarías una App Merchant._
_Si tienes un marketplace donde actúas como intermediario entre compradores y vendedores, entonces te conviene una Platform para manejar los flujos de pago complejos._

9. Verificamos que este asociada la cuenta de tipo Bussines 

10. Correcto, con este proceso PayPal nos acaba de crear las credenciales para el uso de su API 

11. Ahora vamos a nuestro proyecto al archivo de configuarción para colocar estas credenciales. 
El URL se obtiene de API's SDK's - REST APIs - Api Request, tomamos el que dice Sandbox

````
,
  "PayPalSettings": {
    "ClientId": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
    "Secret": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
    "Url": "https://api-m.sandbox.paypal.com"
  }
````
12. Ahora creamos un nuevo controlador llamado CheckoutController 

El primer paso sera leer el archivo de congiguración, por lo tanto se requieren 3 variables que almacenen los valores de las credenciales de PayPal

````
    private string _PaypalClientId { get; set; } = "";
    private string _PaypalSecret { get; set; } = "";
    private string _PaypalUrl { get; set; } = "";
````

Creamos el constructor 

````
 public CheckoutController(IConfiguration configuration)
 {
     _PaypalClientId = configuration["PaypalSettings:ClientId"]!;
     _PaypalSecret = configuration["PaypalSettings:Secret"]!;
     _PaypalUrl = configuration["PaypalSettings:Url"]!;

   
 }
````
Antes de comenzar a operar con los objetos de PayPal necesito obtener un JsonWebToken
Vamos a la documentación en la parte de **Authentication**

Podemos ver que necesitamos enviar un POST request a la liga para obtener el token y nos solicitara el ClientID y ClientSecret

Creamos un nuevo metodo que se llame GetPayPalAccessToken()

````
private async Task<string> GetPaypalAccessToken()
{
    string accessToken = "";


    string url = PaypalUrl + "/v1/oauth2/token";

    using (var client = new HttpClient())
    {
        string credentials64 =
            Convert.ToBase64String(Encoding.UTF8.GetBytes(PaypalClientId + ":" + PaypalSecret));

        client.DefaultRequestHeaders.Add("Authorization", "Basic " + credentials64);

        var requestMessage = new HttpRequestMessage(HttpMethod.Post, url);
        requestMessage.Content = new StringContent("grant_type=client_credentials", null
            , "application/x-www-form-urlencoded");

        var httpResponse = await client.SendAsync(requestMessage);


        if (httpResponse.IsSuccessStatusCode)
        {
            var strResponse = await httpResponse.Content.ReadAsStringAsync();

            var jsonResponse = JsonNode.Parse(strResponse);
            if (jsonResponse != null)
            {
                accessToken = jsonResponse["access_token"]?.ToString() ?? "";
            }
        }
    }


    return accessToken;
}
````

Despues creamos una accion que lo llame solo para probar que genera bien el Token 

````
  /*
  public async Task<string> Token()
  {
      return await GetPaypalAccessToken();
  }
  */
````

Ahora corremos el proyecto, y despues de la diagonal del puerto concatenamos el controlador Checkout/Token 

En este punto nos debería entregar el token para iniciar sesión con PayPal. 

Ahora creemos la vista del Checkout, la llamaremos igual Index

Vamos a agregar unos botones de PayPal. 
Para ello vamos de nuevo la documentación, en la sección de APIs SDKs, luego JavaScript SDK, después Complete Reference y buscamos el apartado de **create order **

Copiamos el script de la conexión 
````

<script src="https://www.paypal.com/sdk/js?client-id=@(ViewBag.PaypalClientId)&currency=USD"></script>

````


