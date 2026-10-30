# Guías

## 1. Base de datos

1. Inicia MySQL 8.0 y abre MySQL Workbench como `root`.
2. Abre `database/imcDb.sql` y ejecútalo completo (Ctrl+Shift+Enter).
3. Verifica los conteos 6, 3 y 5. El script crea el usuario `imcApp` (contraseña `ImcApp2026!`) que usa la aplicación.

## 2. Ejecución en NetBeans y GlassFish 8

1. *File › Open Project* y elige la carpeta `ImcWeb` (proyecto Maven); NetBeans descarga las dependencias.
2. *Properties › Run*: servidor GlassFish Server 8, *Context Path* `/ImcWeb`.
3. *Clean and Build* (ejecuta 11 pruebas unitarias) y *Run*.
4. Abre http://localhost:8080/ImcWeb/ e inicia sesión con `jperez` / `Imc2026!`.

Si MySQL usa otro puerto, cámbialo en `src/main/resources/bd.properties`.

## 3. Pool de conexiones (opcional)

```bash
cp ~/.m2/repository/com/mysql/mysql-connector-j/9.6.0/mysql-connector-j-9.6.0.jar <glassfish8>/glassfish/domains/domain1/lib/
asadmin restart-domain domain1
asadmin create-jdbc-connection-pool --datasourceclassname com.mysql.cj.jdbc.MysqlDataSource --restype javax.sql.DataSource \
  --property 'user=imcApp:password=ImcApp2026!:serverName=localhost:portNumber=3306:databaseName=imcDb:sslMode=DISABLED:allowPublicKeyRetrieval=true' imcPool
asadmin create-jdbc-resource --connectionpoolid imcPool jdbc/imcDb
```

## 4. Pruebas del API

```bash
B=http://localhost:8080/ImcWeb
curl -s -c s.txt -d 'nombreUsuario=jperez&contrasena=Imc2026!' $B/login -o /dev/null
curl -s -b s.txt -H 'Accept: application/json' $B/api/usuarios/1/mediciones
curl -s -b s.txt -H 'Accept: application/xml'  $B/api/usuarios/1/mediciones
curl -i -b s.txt -X POST -H 'Content-Type: application/json' -d '{"peso": 75.3}' $B/api/usuarios/1/mediciones
curl -i $B/api/usuarios/1/mediciones          # 401 sin sesión
curl -i -b s.txt $B/api/usuarios/2/mediciones # 403 otro usuario
```
