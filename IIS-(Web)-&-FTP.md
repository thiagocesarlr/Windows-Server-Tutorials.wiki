# IIS (Web) & FTP

## Instalação do IIS

1. **Abra o Gerenciador de Servidores**.
2. **Clique em “Adicionar Funções e Recursos”**.
3. **Selecione "Instalação baseada em função ou recurso"**.
4. **Escolha o servidor no qual você deseja instalar o IIS**.
5. **Na seção "Funções do Servidor", selecione "Servidor Web (IIS)"**.
6. **Avance e confirme a instalação**.

![Instalação IIS](https://link-da-imagem.com/instalacao-iis.png)

## Configuração do IIS

1. **Abra o Gerenciador do IIS**.
2. **Adicione um novo site**.
   - Clique com o botão direito em "Sites" e selecione "Adicionar Site".
   - Configure o nome do site, caminho físico e bindings.

3. **Configure permissões e autenticidade** conforme necessário.

## Instalação e Configuração do FTP

1. **No Gerenciador do Servidor, adicione o recurso "Serviço de FTP"**.
2. **No Gerenciador do IIS, clique com o botão direito no site e adicione um novo site FTP**.
3. **Configure os detalhes do FTP, como o nome do site, o caminho físico e os bindings**.
4. **Configure as permissões de acesso**.

![Configuração FTP](https://link-da-imagem.com/configuracao-ftp.png)

## Verificação

- Acesse a URL do site no navegador para confirmar que o IIS está funcionando.
- Teste a conexão FTP com um cliente FTP.

