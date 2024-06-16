# DHCP

## Instalação do Servidor DHCP

1. **Abra o "Gerenciador de Servidores"**.
2. **Clique em "Adicionar Funções e Recursos"**.
3. **Selecione a função "Servidor DHCP" e prossiga com a instalação**.

![Instalação DHCP](https://link-da-imagem.com/instalacao-dhcp.png)

## Configuração do Servidor DHCP

1. **Abra a "Ferramenta de DHCP"**.
2. **Crie um novo escopo de DHCP**:
   - Clique com o botão direito em "IPv4" e selecione "Novo Escopo".
   - Siga o assistente para configurar o escopo (intervalo de endereços IP, máscara de sub-rede, etc.).

3. **Configure as opções de DHCP, como gateway padrão e servidores DNS**.

![Configuração do Escopo DHCP](https://link-da-imagem.com/configuracao-dhcp.png)

## Verificação

- Conecte um dispositivo à rede e verifique se ele recebe um endereço IP automaticamente.
- Use o comando `ipconfig /all` para verificar as configurações de DHCP do dispositivo.

