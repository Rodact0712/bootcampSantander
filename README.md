 # Boot Camp Santander 2025

Desafio de Pentest proposto durante o bootcamp.

Neste desafio, utilizei as ferramentas e tecnicas, adquiridas durante o curso,  para explorar vulnerabilidades presentes em um host, que utiliza uma distro Linux conhecida como Metaexploitable2. A distro utilizada para explorar as vulnerabilidades foi o Kali Linux v2025.3. Estas distros foram as mesma utilizadas no decorrer deste curso, em ambiente virtualizado Oracle Virtualbox.

Para reconhecimento e enumeração, foi utilizada a ferramenta Nmap. 

<img width="982" height="502" alt="image" src="https://github.com/user-attachments/assets/809e18ef-5141-40ff-8b62-36c3d20d9303" />

O serviço escolido para explorar as vulnerabilidades foi o MySQL rodando na porta 3306
Foi executado o comando do Nmap, utilizando o script mysql-brute.

<img width="648" height="247" alt="image" src="https://github.com/user-attachments/assets/c279f708-849b-44c2-8696-7be6410719d5" />

O retorno do comando evidenciou que os usuarios "root" e "guest" existem e possuem a senha em branco "empty". 
Para confirmar se a inforamação estava correta, foi efetuado o acesso ao mysql com a credencial "root" sem senha.

<img width="638" height="172" alt="image" src="https://github.com/user-attachments/assets/9dae05fe-060b-4b5f-9fdc-d1bae2506efb" />

Efetuda a query para vericar a existência de banco de dados

<img width="658" height="381" alt="image" src="https://github.com/user-attachments/assets/c0596436-6880-452c-a6b9-ca67d41563db" />

Depois foi acessado o banco "dvwa" e explorada algumas informações

<img width="543" height="643" alt="image" src="https://github.com/user-attachments/assets/9aadc9be-8629-4e10-8ab4-a6c7182e8ef3" />

Foi constatado que o serviço do mysql estava totalmente vulnerável, pois não continha senha para acesso ao serviço e o acesso ainda era de nivel de administrador (root). 

OBS: um dos motivos da escolha do nmpap com o script mysql-brute foi devido a um bug na ferramenta Medusa, que não aceitou a senha em branco. Na tentativa de usar uma wordlist com o modulo "mysql" com a senha em branco, ele não identificou o login valido

<img width="1299" height="638" alt="Captura de tela 2025-10-20 195503" src="https://github.com/user-attachments/assets/9a80a96e-2079-4f7c-9817-49faf064bd9f" />

Porem usando a sintaxe do comando, sem uso de wordlist, ele identifica o login com a senha em branco

<img width="1171" height="110" alt="image" src="https://github.com/user-attachments/assets/47644c0a-2295-4565-bb1e-072df05ebfb3" />

