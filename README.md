# FZ7 HACK — Android companion

Projeto-base Android com Java + C++17 (NDK), menu flutuante local e build via GitHub Actions.

## O que está incluído
- Tela inicial com Key local de demonstração `P`.
- Permissão Android para sobreposição.
- Menu flutuante com botões demonstrativos.
- Biblioteca C++ carregada via JNI.
- Workflow GitHub Actions para gerar APK debug.

## Compilar pelo GitHub
1. Crie um repositório vazio e envie todos os arquivos desta pasta.
2. Abra **Actions** no GitHub.
3. Execute **Build FZ7 HACK APK** ou faça push na branch `main`.
4. Abra a execução concluída e baixe o artifact `FZ7-HACK-debug`.

## Observações
- A Key `P` é apenas uma trava local de demonstração; não é autenticação segura.
- O menu só oferece ações locais demonstrativas. Não altera o Free Fire nem injeta código no jogo.
- O projeto não implementa bypass de anti-cheat, leitura/escrita de memória ou patch de bibliotecas.
- A integração Shizuku não foi ativada porque as funções incluídas não precisam de privilégios adicionais. Shizuku não é um injetor universal.
- Para publicar, configure uma assinatura release e revise permissões e políticas Android.
