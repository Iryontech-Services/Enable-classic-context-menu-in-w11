# Restaurar Menu de Contexto Clássico do Windows 10 no Windows 11

Este script habilita o menu de contexto clássico do Windows 10 no Windows 11, eliminando a necessidade de clicar em **"Mostrar mais opções"** para acessar todas as opções disponíveis no clique com o botão direito. [1](https://projel5-my.sharepoint.com/personal/quevem_cruz_retaprojel_com_br/Documents/Arquivos%20de%20Microsoft%20Copilot%20Chat/desable_context_menu_w11.txt)

## 📄 O que o script faz

O script executa os seguintes comandos:

```bat
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve

taskkill /f /im explorer.exe
start explorer.exe
