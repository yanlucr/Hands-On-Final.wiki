
# Relatório de Portabilidade para Moto G100

Este documento descreve o processo realizado para portar o sistema operacional LineageOS para o dispositivo Moto G100, incluindo as tarefas executadas e pendentes.

---

## Tarefas Realizadas - Semanas 1 e 2

### 1. **Baixar e Compilar o Código Fonte do LineageOS**
O primeiro passo foi realizar o download do código fonte do **LineageOS**. A compilação foi ajustada para o dispositivo **Moto G100** (codinome `nio`), incluindo a configuração do ambiente de compilação e a adaptação do código para o hardware.

#### **Comandos Utilizados:**
```bash
cd ~/android/lineage
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-21.0
repo sync
```

---

### 2. **Extração dos Arquivos Proprietários**
Para prosseguir com a compilação, foi necessário extrair os arquivos proprietários específicos do dispositivo. Isso foi feito diretamente via ADB.

#### **Comandos para Configuração e Extração:**
```bash
source build/envsetup.sh
breakfast nio
adb root
cd ~/android/lineage/device/motorola/nio/
./extract-files.sh
breakfast nio
```

---

### 3. **Atualização do Kernel Linux do Moto G100**
Uma atualização do kernel foi realizada para garantir compatibilidade e suporte aos drivers do dispositivo.

#### **Comando Utilizado:**
```bash
mka kernel
```

#### **Imagens de Saída:**
![Kernel Compilation - Image 1](https://github.com/user-attachments/assets/41d17f73-cb34-453b-b84b-737b9307b3e9)  
![Kernel Compilation - Image 2](https://github.com/user-attachments/assets/258e7c72-6033-40a4-8851-7856211bd270)

---

### 4. **Teste de Módulo: SmartLamp**
Como parte dos testes iniciais, foi implementado o módulo `SmartLamp` no kernel para validar o processo de exportação e configuração de novos drivers.

#### **Processo Realizado:**
- Diretório criado em: `kernel/motorola/sm8250/drivers/smartlamp/`.
- Arquivos copiados:
  ```bash
  cp -r -p /opt/devtitans/kernel/smartlamp-module-phone/ smartlamp/
  ```
- Configuração do módulo com `menuconfig`:
  ```bash
  make ARCH=arm64 menuconfig
  ```

#### **Problema Encontrado:**
O arquivo de configuração `arch/arm64/configs/vendor/lineageos_nio_defconfig` estava em um caminho diferente, impossibilitando a conclusão da configuração. Esse problema está sendo investigado.

---

## Tarefas Realizadas - Semana 3

### 1. **Configuração do Ambiente de Build com `ccache`**
Para otimizar futuras compilações, configurei o `ccache` com um limite de armazenamento de 75GB.

#### **Configuração:**
- **Caminho de instalação:** `/media/$USER/AOSP/ccache`
- **Link de referência:** [Instalação do ccache - GitHub](https://github.com/ccache/ccache)

---

### 2. **Build do AOSP**
Realizei a compilação do AOSP para o Moto G100.

#### **Detalhes:**
- **Duração:** ~21 horas (tempo elevado devido à ausência de cache no primeiro build).
- **Imagem do terminal durante a build:**
  
  ![Build Screenshot](https://github.com/user-attachments/assets/51d0593d-ad16-45a3-a90f-8548db7f150a)

---

### 3. **Modificações no SystemUI**
Implementei alterações em dois arquivos do SystemUI:

1. **`RotationButtonController.java`:**
   - Local:  
     `android/lineage/frameworks/base/packages/SystemUI/shared/src/com/android/systemui/shared/rotation/RotationButtonController.java`

2. **`VideoView.java`:**
   - Local:  
     `android/lineage/frameworks/base/core/java/android/widget/VideoView.java`

---

### 4. **Envio da Build Modificada para o Moto G100**
Após a compilação, a build foi enviada para o dispositivo via ADB.

#### **Comandos Utilizados:**
```bash
adb reboot recovery
adb sideload out/target/product/nio/lineage-21.0-20250122-UNOFFICIAL-nio.zip
```

#### **Imagem do Envio:**
![Envio da Build](https://github.com/user-attachments/assets/5939e9dd-4d5d-4c27-9071-57c10a072ec0)

---

### 5. **Teste Inicial de Rotação**
Realizei testes iniciais para validar a funcionalidade de rotação automática.

#### **Logs Relevantes:**
- **Logcat (Erro):**
  ```bash
  logcat | grep -i "rotation"
  ```
  Resultado:  
  ![Logcat - Erro de Rotação](https://github.com/user-attachments/assets/0dd6e8b7-d6bf-464d-9f46-8214ab6727b7)

  **Comentário:** A mensagem de erro "Failed to read platform preprocess rotation" sugere a ausência de configurações essenciais para preprocessamento. Próximo passo: Verificar dependências no código do SystemUI.

- **Logcat (Interação com Vídeo):**
  ```bash
  logcat | grep "video"
  ```
  Resultado:  
  ![Logcat - Interação com Vídeo](https://github.com/user-attachments/assets/c8b473d9-2531-46a4-bf8e-a5b7c72696c6)

  **Observação:** Logs mostram que a reprodução de vídeos está sendo reconhecida corretamente no `VideoView`.

- **Logcat (Rotação no `RotationButtonController`):**
  ```bash
  logcat | grep "RotationButtonController"
  ```
  Resultado:  
  - **Print 1:** "Vídeo rodando e rotacionando o telefone"  
    ![Logcat - Rotação 1](https://github.com/user-attachments/assets/10cf3674-d72f-4db3-824b-1f8df54f094d)
  - **Print 2:** "Vídeo parado e rotacionando o telefone"  
    ![Logcat - Rotação 2](https://github.com/user-attachments/assets/568a2728-61c2-4f7c-bcc3-40d0d6792a76)

  **Observação:** Os logs indicam que o botão de rotação foi acionado, mas não houve mudanças visuais na tela.

---

## Observações Gerais
1. **Erro de Preprocessamento de Rotação:** O problema pode estar relacionado a permissões ou dependências ausentes.
2. **Funcionamento Parcial:** A detecção de vídeos está funcionando, mas a rotação não está sendo refletida visualmente.
3. **Próximo Passo:** Revisar a integração entre `RotationButtonController` e o SystemUI.

---

## Próximos Passos
1. Depurar e corrigir o erro de preprocessamento de rotação.
2. Garantir que as modificações no `RotationButtonController` e `VideoView` sejam corretamente aplicadas.
3. Testar a funcionalidade com diferentes cenários e players.

---
