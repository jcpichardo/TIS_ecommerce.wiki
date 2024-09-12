Abrir el explorador de servidores y conectar la BD

![image](https://github.com/user-attachments/assets/e155ecd8-a56c-4a51-9c01-e3d1b48af5cc)

Copiar la cadena de conexión y pegarla en el archivo de configuración del proyecto "appsettings"

{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": { "DefaultConnection": "Data Source=.;Initial Catalog=db_ecommerce;Persist Security Info=True;User ID=sa;Password=xxxxxxxx;Encrypt=False;Trust Server Certificate=True" }
}
