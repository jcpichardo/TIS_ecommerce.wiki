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
# 8. IMPLEMENTANDO UN PROTOTIPO DE VENTANA DE PAGOS

Ahora creamos un nuevo controlador llamado CheckoutController 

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


            string url = _PaypalUrl + "/v1/oauth2/token";

            using (var client = new HttpClient())
            {
                string credentials64 =
                    Convert.ToBase64String(Encoding.UTF8.GetBytes(_PaypalClientId + ":" + _PaypalSecret));

                //En el encabezado "Authorization", el valor "Basic " indica el tipo de autenticación, seguido de las credenciales codificadas en 
                //Base64. 
                //Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ= El encabezado en texto plano se veria asi. 

                client.DefaultRequestHeaders.Add("Authorization", "Basic " + credentials64);


                //Crear una solicitud HTTP POST con HttpRequestMessage y
                //establecer el contenido en "grant_type=client_credentials".
                //Esto se usa típicamente en el flujo de autenticación de OAuth 2.0,
                //donde el cliente solicita un token de acceso para acceder a recursos protegidos.


                //es importante establecer el encabezado Content-Type en "application/x-www-form-urlencoded"
                //ya que el cuerpo de la solicitud está en formato URL codificada.

                var requestMessage = new HttpRequestMessage(HttpMethod.Post, url);
                requestMessage.Content = new StringContent("grant_type=client_credentials", null
                    , "application/x-www-form-urlencoded");

                var httpResponse = await client.SendAsync(requestMessage);

                //Esperamos la siguiente respuesta

//                {
//                    "scope": "https://uri.paypal.com/services/invoicing https://uri.paypal.com/services/disputes/read-buyer https://uri.paypal.com/services/payments/realtimepayment https://uri.paypal.com/services/disputes/update-seller https://uri.paypal.com/services/payments/payment/authcapture openid https://uri.paypal.com/services/disputes/read-seller https://uri.paypal.com/services/payments/refund https://api-m.paypal.com/v1/vault/credit-card https://api-m.paypal.com/v1/payments/.* https://uri.paypal.com/payments/payouts https://api-m.paypal.com/v1/vault/credit-card/.* https://uri.paypal.com/services/subscriptions https://uri.paypal.com/services/applications/webhooks",
//                    "access_token": "A21AAFEpH4PsADK7qSS7pSRsgzfENtu-Q1ysgEDVDESseMHBYXVJYE8ovjj68elIDy8nF26AwPhfXTIeWAZHSLIsQkSYz9ifg",
//                    "token_type": "Bearer",
//                    "app_id": "APP-80W284485P519543T",
//                    "expires_in": 31668,
//                    "nonce": "2020-04-03T15:35:36ZaYZlGvEkV4yVSz8g6bAKFoGSEzuy3CQcz3ljhibkOHg"
//                  }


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

Después creamos una acción que lo llame solo para probar que genera bien el Token 

````
  /*
  public async Task<string> Token()
  {
      return await GetPaypalAccessToken();
  }
  */
````

Ahora corremos el proyecto, y después de la diagonal del puerto concatenamos el controlador Checkout/Token 

En este punto nos debería entregar el token para iniciar sesión con PayPal. 

LISTO, ya tenemos conexión con PayPal, ya sabe que existimos. 


Ahora creemos la vista del CheckoutController pero ya con botones de Paypal, la llamaremos igual Index

Vamos a agregar los botones de PayPal. 
Para ello vamos de nuevo la documentación, en la sección de APIs SDKs, luego JavaScript SDK, después Complete Reference y buscamos el apartado de **create order **

Copiamos el script de la conexión 

````
<script src="https://www.paypal.com/sdk/js?client-id=YOUR_CLIENT_ID&currency=USD"></script>
````

Observamos que nos está solicitando el ClientID, lo tenemos en el conrolador, entonces lo pasamos por ViewBag

````
 public IActionResult Index()
 {
     ViewBag.PaypalClientId = _PaypalClientId;
     return View();
 }
````
````
<script src="https://www.paypal.com/sdk/js?client-id=@(ViewBag.PaypalClientId)&currency=USD"></script>
````

Creamos los div de la vista. 

````
<div class="mx-auto p-4 rounded border shadow" style="width: 420px;">
    <h2 class="text-center mb-5">Complete your order</h2>
    <div class="form-group mb-3">
        <label class="form-label">Total Amount($)</label>
        <input type="number" class="form-control" id="totalAmount" step='0.01'>
    </div>
    <br />
    <div id="notification-container"></div>
    <div id="paypal-button-container"></div>
</div>
````

El ultimo div nos indica que mostraremos los botones de PayPal, por lo cual tendremos que colcoar los scripts que haran la funcionalidad. Los scripts los encontraremos en la documentación. 

````
<script>
            paypal.Buttons({
                async createOrder() {
                    const response = await fetch("/my-server/create-paypal-order", {
                        method: "POST",
                        headers: {
                            "Content-Type": "application/json",
                        },
                        body: JSON.stringify({
                            cart: [{
                                sku: "YOUR_PRODUCT_STOCK_KEEPING_UNIT",
                                quantity: "YOUR_PRODUCT_QUANTITY",
                            }]
                        })
                    });

                    const order = await response.json();

                    return order.id;
                }
            }).render('#paypal-button-container');
        </script>
````

Modificamos el script para adecuarlo a nuestras necesidades. 

````
<script>
    paypal.Buttons({
        async createOrder() {
            const response = await fetch("@Url.ActionLink("CreateOrder", "Checkout")", {
                method: "POST",
                headers: {
                    "Content-Type": "application/json",
                },
                body: JSON.stringify({
                    amount: document.getElementById("totalAmount").value
                })
            });

            const order = await response.json();

            return order.id;
        }
    }).render('#paypal-button-container');
</script>
````

Ahora mostramos las notificaciones que nos envié el API de PayPal en el contendor
````
,

        onCancel(data) {
            document.getElementById("notification-container").innerHTML = `
                        <div class='alert alert-danger alert-dismissible fade show' role='alert'>
                            <strong>Payment Canceled!</strong>
                            <button type='button' class='btn-close' data-bs-dismiss='alert' aria-label='Close'></button>
                        </div>
                    `;
        },

        onError(err) {
            document.getElementById("notification-container").innerHTML = `
                        <div class='alert alert-danger alert-dismissible fade show' role='alert'>
                            <strong>An error occured! Please retry later.</strong>
                            <button type='button' class='btn-close' data-bs-dismiss='alert' aria-label='Close'></button>
                        </div>
                    `;
        }
````

Llamamos este prototipo desde el NavBar

````
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Checkout" asp-action="Index">Checkout</a>
</li>
````
Podemos observar que envía errores, esto debido a que no existe el evento CreateOrder dentro del controlador Checkout

Vamos a crearlo 
````
 [HttpPost]
 public async Task<JsonResult> CreateOrder([FromBody]JsonObject data)
 {
     var totalAmount = data?["amount"]?.ToString();

     //Si el monto es vacio returnamos el Id de orden vacio 
     if (totalAmount == null)
     {
         return new JsonResult(new { Id = "" });
     }
     //Si el monto es correcto, hacemos una petición al servidor de PayPal
     return new JsonResult(new { Id = "" });
 }
````




