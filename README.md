# Engenharia de Software Aplicada ao Desenvolvimento Colaborativo de Ferramentas para Avaliação Médica em Ambientes de Saúde Comunitária - NetBeans 21

---

## 🚀 **CONFIGURAÇÃO RÁPIDA**

### **Pré-requisitos:**
- ✅ **Docker Desktop** instalado

### **Passos para Executar:**

#### 1. **Faça o clone da imagem no repositório GitHub:**
```
git clone https://github.com/IFSP-SaoJoaodaBoaVista/projeto_extensao_2025.git
```

#### 2. **Acessar a pasta local (via command ou terminal):**
```
projeto_extensao_2025\avaliacao-sistema-atual\ 
```

#### 2. **Executar com Docker (via command ou terminal)**
```
docker-compose up -d --build
```

#### 3. **Acessar a Aplicação (via navegador)**
```
URL: http://localhost:8082/avaliacao-sistema/
```

## 🗄️ **BANCO DE DADOS**

### **Configuração:**
```properties
# persistence.xml
URL: jdbc:mariadb://db:3306/unifae_med_app
Driver: org.mariadb.jdbc.Driver
Usuário: unifae_med_app
Senha: unifae_med_app
```


## 🎯 **PROJETO CONFIGURADO PARA NETBEANS 21**

Confira em avaliacao-sistema-atual/README_NETBEANS21.md


*Desenvolvido para Projeto de Extensão: Engenharia de Software Aplicada ao Desenvolvimento Colaborativo de Ferramentas para Avaliação Médica em Ambientes de Saúde Comunitária*
*Configurado especificamente para NetBeans 21 + Tomcat 10.1.42 + JDK21*
