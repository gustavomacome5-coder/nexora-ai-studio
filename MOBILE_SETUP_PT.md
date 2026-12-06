# Preparar o NEXORA pelo telemóvel Android

## 1. Extrair o projeto
1. Descarregue o ZIP do projeto.
2. Abra o gestor de ficheiros do Android e extraia o ZIP para uma pasta chamada `NEXORA`.
3. Abra o Acode e escolha essa pasta para visualizar/editar os ficheiros.

## 2. Criar repositório GitHub pelo navegador
1. Abra https://github.com e inicie sessão.
2. Crie um repositório novo, por exemplo `nexora-ai-studio`.
3. No site do GitHub, use Add file > Upload files e envie o conteúdo da pasta do projeto (incluindo a pasta oculta `.github`, se o navegador/gestor de ficheiros a mostrar).
4. Faça Commit changes na branch `main`.

## 3. Compilar o APK na nuvem
O workflow `.github/workflows/android-apk.yml` compila a aplicação automaticamente quando há um push para `main`.
Também pode abrir o separador Actions no repositório, escolher `Build NEXORA Android APK` e tocar em Run workflow.
Quando terminar:
- Abra a execução concluída.
- Na secção Artifacts, descarregue `nexora-ai-studio-debug-apk`.
- Extraia o artefacto e instale `app-debug.apk` no Android, permitindo a instalação dessa origem se o sistema solicitar.

## Limitações importantes
- O APK gerado é de depuração, não uma versão de lançamento assinada para distribuição.
- A interface atual é um protótipo funcional de navegação, ainda sem ligação Android ao backend.
- O backend inclui integração inicial do lado do servidor com Runway, mas a criação real requer chave API, conta/créditos, alojamento HTTPS, fila persistente, armazenamento e serviço FFmpeg para montar os segmentos.
- Não coloque chaves API no Acode, no GitHub ou dentro do APK. Configure-as como variáveis secretas no serviço de alojamento do backend.
- Nunca publique dados pessoais, senhas ou chaves secretas no repositório.
