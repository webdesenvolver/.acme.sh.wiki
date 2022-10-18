## Codigos Uteis
#### *** instalar ssl para unico site ou subdominio: *** 
./acme.sh --server letsencrypt  \
     --issue  -d  seudominio.com \
     -w /home/xxxxxxxx/public_html
     
 #### *** instalar o backup acme por esse repositorio: *** 
 git clone https://github.com/aldejan/AutoSSL.git
 
 cd AutoSSL
 
 ./acme.sh --install -m seuemail@gmail.com
 
 obs: coloque todos os arquivos em permissao 755
 
 #### *** instalar o backup acme por esse repositorio: *** 
 git clone https://github.com/aldejan/acme.sh.git
 
 cd acme.sh
 
 ./acme.sh --install -m seuemail@gmail.com