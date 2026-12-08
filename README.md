# TP13 — Web Service SOAP avec Spring Boot & Apache CXF

Ce projet implémente un service web SOAP (`BanqueWS`) pour la gestion de comptes bancaires (`Compte`) avec **Spring Boot 3.5.8**, **Apache CXF 4.0.2**, **Spring Data JPA** et une base de données en mémoire **H2**.

---

## 🛠️ Technologies utilisées

- **Java 17**
- **Spring Boot 3.5.8** (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`)
- **Apache CXF 4.0.2** (`cxf-spring-boot-starter-jaxws`)
- **Base de données H2** (en mémoire : `jdbc:h2:mem:testdb`)
- **Lombok**
- **Maven**

---

## 📁 Structure du projet

```text
src/main/java/com/example/tp13_web_service_soap/
├── Tp13WebServiceSoapApplication.java   # Point d'entrée Spring Boot
├── config/
│   └── CxfConfig.java                   # Publication du endpoint SOAP sur /ws
├── entities/
│   ├── Compte.java                      # Entité JPA & JAXB
│   └── TypeCompte.java                  # Enum (COURANT, EPARGNE)
├── repositories/
│   └── CompteRepository.java            # Interface JpaRepository<Compte, Long>
└── ws/
    └── CompteSoapService.java           # Service SOAP (@WebService(serviceName = "BanqueWS"))
```

---

## 🚀 Lancement du projet

1. Compiler le projet :
   ```powershell
   mvn clean compile
   ```
2. Démarrer l'application Spring Boot :
   ```powershell
   mvn spring-boot:run
   ```
3. L'application écoute sur le port **`8082`** (`server.port=8082` dans `src/main/resources/application.properties`).

---

## 🌐 Endpoints disponibles

- **Endpoint SOAP :** `http://localhost:8082/services/ws`
- **WSDL :** `http://localhost:8082/services/ws?wsdl`
- **Console H2 :** `http://localhost:8082/h2-console`
  - **JDBC URL :** `jdbc:h2:mem:testdb`
  - **User Name :** `sa`
  - **Password :** *(vide)*

### Vérification du WSDL
![WSDL BanqueWS](capture/1.png)

### État initial de la base H2
![Console H2 initiale](capture/Screenshot%202026-12-08%20161431.png)

---

## 🧪 Tests avec Postman

Dans Postman, configurez chaque requête comme suit :
- **Méthode :** `POST`
- **URL :** `http://localhost:8082/services/ws`
- **Header :** `Content-Type: text/xml; charset=utf-8`
- **Body :** `raw` → `XML`

### 1. Créer un compte (`createCompte`)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ws="http://ws.tp13_web_service_soap.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:createCompte>
         <solde>5000.0</solde>
         <type>COURANT</type>
      </ws:createCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

![Test Postman createCompte](capture/2.png)

Vérification dans la console H2 après création :

![Console H2 après createCompte](capture/3.png)

---

### 2. Lister tous les comptes (`getComptes`)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ws="http://ws.tp13_web_service_soap.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:getComptes/>
   </soapenv:Body>
</soapenv:Envelope>
```

![Test Postman getComptes](capture/4.png)

---

### 3. Récupérer un compte par ID (`getCompteById`)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ws="http://ws.tp13_web_service_soap.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:getCompteById>
         <id>1</id>
      </ws:getCompteById>
   </soapenv:Body>
</soapenv:Envelope>
```

---

### 4. Supprimer un compte (`deleteCompte`)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ws="http://ws.tp13_web_service_soap.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:deleteCompte>
         <id>1</id>
      </ws:deleteCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

![Test Postman deleteCompte](capture/5.png)

Vérification dans la console H2 après suppression :

![Console H2 après deleteCompte](capture/6.png)
