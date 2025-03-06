# Yan Lucas Cavalcante Rodrigues
[Semana 1] - 07/01 até 09/01
- [x] Criação do repositório e do template inicial da Wiki
- [x] Definição e separação das atividades principais e subtarefas da equipe
- [x] Exploração do código fonte Android para busca de arquivos relevantes a rotação de tela

[Semana 2] - 09/01 até 16/01
- [x] Implementação inicial da rotação de tela (funciona para qualquer áudio)
- [x] Implementação alternativa da rotação de tela (funciona apenas para galeria)

[Semana 3] - 21/01 até 23/01
- [x] Busca por outras maneiras de identificar um vídeo tocando (implementação não funcionando no G100)

[Semana 4] - 28/01 até 30/01
- [x] Reimplementação da lógica de rotação de tela (broadcasting para serviço de sistema)
- [x] Porte da funcionalidade e da reintrodução da galeria do AOSP no g100-

[Semana 5] - 04/02 até 06/02
- [x] Porte do serviço de sistema no g100 (sem aplicativos funcionando, mas serviço funcionando via cli)

[Semana 6] - 11/02 até 13/02
- [x] Modificação da galeria do lineageos para usar serviço do sistema

# Alcir Heber Castro Figueiredo
[Semana 1] - 07/01 até 09/01
- [x] Testes iniciais para estudar o comportamento do android ao rodar vídeos
- [x] Exploração inicial do código fonte do android (SystemUI, MediaRouter, AudioService)
- [x] Participação da organização do planejamento das atividades da equipe

[Semana 2] - 09/01 até 16/01
- [x] Implementação inicial da rotação de tela (funciona para qualquer áudio)

[Semana 3] - 21/01 até 23/01
- [x] Busca por outras maneiras de identificar um vídeo tocando 

[Semana 4] - 28/01 até 30/01
- [x] Reimplementação da lógica de rotação de tela (broadcasting para serviço de sistema)

[Semana 5] - 04/02 até 06/02
- [x] Trabalhos iniciais para implementação da animação de carregamento utilizando shaders
- [x] Confecção dos slides para a apresentação do ciclo 2

[Semana 6] - 11/02 até 13/02
- [x] Aprimoramento pontual da animação de carregamento
- [x] Apoio na preparação dos slides, produzindo diagrama da arquitetura da rotação de tela
 
# Odalisio Leite da Silva Neto

[Semana 1] - 07/01 até 09/01
- [x] Baixar o código fonte do LineageOS e compilar com o dispositivo G100
- [x] Extrair os arquivos proprietários do dispositivo G100
- [x] Explorar, inicialmente, os arquivos de kernel
- [x] Auxílio no planejamento através da distribuição e organização do cronograma Grantt

[Semana 2] - 09/01 até 16/01
- [x] Preparo e apresentação do projeto aos orientadores
- [x] Planejamento do uso do ccache para otimizar a compilação

[Semana 3] - 21/01 até 23/01
- [x] Multiplas compilações (duração em média de 10h)
- [x] Implementação do RotationButtonController.java ao código do LineageOS 21.0)
- [x] Build e envio da versão ao G100
- [x] Teste da funcionalidade
- [x] Melhorias da wiki home e da task 3.

[Semana 4] - 28/01 até 30/01

- [x] Tentativas de fazer o porte da funcionalidade e da reintrodução da galeria do AOSP no g100
- [x] Leitura de código fonte LineageOS/android_device_motorola_nio e LineageOS/android_vendor_lineage para descobrir onde está definido o Glimpse

[Semana 5] - 04/02 até 06/02

- [x] Porte do serviço de sistema no g100 (sem aplicativos funcionando, mas serviço funcionando via cli)
- [x] Leitura do código fonte para entendimento dos shaders

[Semana 6] - 11/02 até 23/02

- [x] Leitura do código fonte para entendimento dos shaders
- [x] Uso do AGSL Playground para testar os shaders de carregamento de borda
- [x] Criação de um shader de carregamento e um vídeo de demonstração
- [x] Criação da apresentação e organização da wiki
- [x] Descoberta dos arquivos necessários para a animação do carregamento da bateria: LoadingAnimation.kt
- [x] Criação do arquivo BorderShader.kt para incorporar o shader
- [x] Incorporação do shader criado no LineageOs e teste de funcionalidade (Não funcionando ainda)
> O código não aparenta ser chamado


[Semana 7] - 18/02 até 28/02


- [x] Após diversos testes, foi notado que o arquivo LoadingAnimation.kt é uma funcionalidade depreciada. Dessa forma, o foco foi em fazer modificações no [WiredChargingRippleController.kt](https://github.com/yanlucr/Hands-On-Final/commit/02b12dd866cf7158c7adc800322d544c347ed4be#diff-7d598964a45e4907fb76ec73d2e1c245a87a07952c367497f179075ee72c2ccd)
  * Uma das descobertas vendo o código fonte é a possibilidade de obter o nível da bateria através do batteryChangeStateCallback:
![image](https://github.com/user-attachments/assets/1dce67f8-af56-49e2-b8d9-d918d99b7388)
- [x] Correção do shader criado no LineageOs e teste de funcionalidade funcionando corretamente.
* Reformulação do shader com as seguintes correções principais:
  * Cálculo de distância (SDF) da borda
  * Retorno do shader seguindo a [documentação do RuntimeShader](https://developer.android.com/reference/android/graphics/RuntimeShader):

![image](https://github.com/user-attachments/assets/dba91dac-52b8-491e-ae03-5e0101b964ee)

Nota: Foi concluído após diversos testes entre AGSLPlayground e no G100 que não existia problema no shader em si. E, com isso, olhando a documentação foi percebida a necessidade de multiplicar o alpha para cada coordenada (que não se faz necessário no AGSLPlayground). Com isso, a animação ocorre normalmente.
 



# Lucas do Nascimento Silva
[Semana 1] - 07/01 até 09/01
- [x] Exploração dos códigos fontes: RippleShader e RippleView

[Semana 2] - 09/01 até 16/01
- [x] Conversão dos Shader (Circle, Ellipse e Rounded Box) para Python
- [X] Criaçao de um novo Shader para carregamento
- [ ] Implementação do novo Shader

[Semana 3] - 21/01 até 23/01
- [x] implementação da animação de carregamento no Android Studio

[Semana 4] - 28/01 até 30/01
- [x] testes de cenário na animação de carregamento 

[Semana 5] - 04/02 até 06/02
- [ ] Port da animação para AOSP

[Semana 6] - 11/02 até 13/02
- [x] conversão de kotlin para java da animação de carregamento


# Pedro Jorge de Oliveira Sena Junior