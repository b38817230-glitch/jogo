# EcoCity — Química em Ação | Beta 2.0

RPG ambiental 2D offline para Android, em português brasileiro. Você é um jovem pesquisador que chega à Vila Esperança para investigar poluentes e restaurar a comunidade. O projeto preserva a Activity Android e o conteúdo didático da Alpha, substituindo o simulador isométrico pelo mundo explorável.

## Como jogar agora, sem compilar

Abra `app/src/main/assets/index.html` em um navegador moderno, mantendo todos os arquivos na mesma pasta. A prévia HTML autocontida fornecida separadamente também permite jogar sem instalar dependências. A versão de navegador é apenas complementar; o aplicativo Android é o produto compilável. O armazenamento de navegador depende das permissões da origem local.

- **PC:** WASD/setas para andar, E para interagir, I para a mochila, Escape para pausar.
- **Celular:** jogue na horizontal, use o direcional, Ação e a ferramenta rápida. Aproxime-se de portas, moradores, amostras e canteiros.
- Comece conversando com Marina ou Dra. Íris. Consulte o mapa e o diário; os marcadores amarelos mostram o objetivo atual.
- Investigue quatro evidências por capítulo, faça a análise no laboratório e entregue o laudo no destino indicado. Complete as missões do solo, água e ar.
- Entre na sua casa e aproxime-se da cama para dormir. A campanha oferece 15 ações comunitárias diferentes (Sofia, Miguel ou praça) e uma celebração a partir do dia 16, após completar os três capítulos. As atividades continuam depois.
- Plante, regue em dias consecutivos, colha e venda hortaliças. Colete garrafas limpas e resíduos orgânicos para fabricar vasos e composto. Pesque virtualmente para monitorar a fauna, sem consumo. Faça pedidos de moradores e invista no jardim e nos painéis solares.

## Gerar APK com GitHub Actions (sem instalar Android Studio)

1. Extraia o ZIP. Crie um repositório vazio no GitHub (pode ser privado).
2. Envie **o conteúdo** da pasta `EcoCity_Beta`, incluindo a pasta oculta `.github/workflows/apk.yml`, à raiz do repositório. Não envie o ZIP fechado. Para garantir que a pasta oculta seja incluída, use Git no computador:

```bash
git init
git add .
git commit -m "EcoCity Beta 2.0"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

3. Na página do repositório, clique em **Actions → Compilar APK Android → Run workflow**. O fluxo também executa automaticamente a cada push na branch main ou master.
4. O servidor configura Java 17, Android SDK 35, Gradle 8.9 e Node 22, executa os testes das regras, compila `assembleDebug` e verifica a assinatura.
5. Quando a execução terminar com sucesso, abra-a e baixe o artifact `EcoCity-Beta-2-Android-APK`. Extraia o `app-debug.apk`.
6. Transfira o APK para o Android, abra-o e, se solicitado, permita instalação de apps desconhecidos para o aplicativo que está abrindo o arquivo. Revogue essa permissão depois. Não precisa da Play Store. O jogo não usa INTERNET, contas ou APIs.

O GitHub exige conta e acesso à internet **apenas para a compilação**; o jogo instalado é offline. O APK debug é assinado com chave de desenvolvimento, indicado para testes e projeto escolar, não para publicação comercial. Este fluxo está configurado, mas não foi executado neste ambiente.

## Gerar APK pelo Android Studio

1. Instale Android Studio com JDK 17 e o Android SDK Platform 35 + Build Tools 35.0.0 pelo SDK Manager.
2. Abra a pasta raiz que contém `settings.gradle`, não somente `app`.
3. O projeto usa Android Gradle Plugin 8.7.3 e Gradle 8.9. Não foi incluído binário `gradle-wrapper.jar`; configure uma distribuição local Gradle 8.9 no Android Studio, ou instale Gradle 8.9 no PATH. O download das ferramentas exige internet.
4. Sincronize. No terminal da raiz: `gradle :app:assembleDebug` (ou use Build > Build App Bundle(s)/APK(s) > Build APK(s), conforme a versão do Android Studio).
5. O resultado fica em `app/build/outputs/apk/debug/app-debug.apk`. Instale conforme descrito acima. Opcional: `adb install -r app/build/outputs/apk/debug/app-debug.apk` com depuração USB ativada.

## Atualização da Alpha e salvamentos

- Pacote mantido: `br.com.ecocity`. VersionCode 2, versionName 2.0, minSdk 23, targetSdk 35.
- A Beta usa `ecocity-rpg-v2`; a chave `ecocity-save-v1` da Alpha não é convertida ou sobrescrita. É necessário começar uma nova aventura, pois a estrutura do jogo mudou. Não desinstale a Alpha sem antes preservar os dados importantes; desinstalar normalmente apaga o armazenamento local.
- Atualização sobre a Alpha só funciona se o APK novo e o anterior tiverem a mesma chave de assinatura. Chaves debug em máquinas/runs diferentes podem divergir. Se o Android rejeitar a atualização, gere ambos com a mesma chave, ou use outro aparelho para testar a Beta. Não há backup automático externo.

## Estrutura

- `app/src/main/java/br/com/ecocity/MainActivity.java`: Activity, WebView local e bloqueio de rede.
- `app/src/main/assets/`: interface, motor de regras, mundo de 76 × 52 tiles, conteúdo Alpha, sprites PNG e código de renderização Canvas 2D.
- `tools/art.py`: gerador original dos sprites e ícone (Python + Pillow; não precisa executar para jogar).
- `tests/`: testes Node e teste opcional de navegador com Playwright.
- `.github/workflows/apk.yml`: compilação e verificação de assinatura em CI.
- `docs/CHANGELOG.md`, `docs/TESTES.md`: alterações, verificações e limites.

## Testar

`node --test tests/engine.test.js`

Teste gráfico opcional: instale Playwright Python e Chromium; defina `CHROMIUM_PATH` se necessário; execute `python tests/browser_test.py`. O teste usa injeção local em página em branco e armazenamento simulado, não APK. Não necessita de servidor público.

## Escopo e segurança

A versão é uma beta jogável com arte pixelada original gerada programaticamente e mecânicas simplificadas. O mapa é conectado, as portas abrem interiores pequenos, os moradores patrulham regiões e têm falas/amizade; não há rotinas complexas completas, personalização profunda de casa, sistema de relações narrativas extensas nem qualidade visual comercial equivalente a Stardew Valley. Pesca é uma ação probabilística; laboratório usa desafios de interpretação e uma atividade de balanceamento com coeficientes. Não há física química real. Os indicadores são índices didáticos fictícios. Toda coleta e toda experiência são virtuais. Não manipule resíduos perigosos ou água contaminada na vida real.

A compilação Android e o desempenho em celulares reais permanecem pendentes. O SDK/Gradle não estão instalados neste ambiente. Consulte `docs/TESTES.md` para a distinção entre o que foi verificado e o que ainda precisa ser validado.
