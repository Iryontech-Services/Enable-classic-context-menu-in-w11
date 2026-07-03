# Restaurar o Menu de Contexto Clássico do Windows 10 no Windows 11

## 📋 Descrição

Este script foi criado para habilitar o menu de contexto clássico do Windows 10 no Windows 11.

Por padrão, o Windows 11 utiliza um novo menu de contexto simplificado ao clicar com o botão direito do mouse em arquivos, pastas ou na área de trabalho. Para acessar todas as opções tradicionais, normalmente é necessário clicar em **"Mostrar mais opções"**.

Ao executar este script, o Windows volta a exibir diretamente o menu de contexto clássico, semelhante ao utilizado no Windows 10. [1](https://projel5-my.sharepoint.com/personal/quevem_cruz_retaprojel_com_br/Documents/Arquivos%20de%20Microsoft%20Copilot%20Chat/desable_context_menu_w11.txt)

---

## 🔧 O que o script faz

O script executa os seguintes comandos:

```bat
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve

taskkill /f /im explorer.exe
start explorer.exe
