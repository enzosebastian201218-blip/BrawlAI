# Brawl AI — Red Competitive (starter 0.1.0)

Projeto inicial Android/Kotlin para Android Studio.

## O que já existe
- Dashboard escuro/vermelho em Jetpack Compose.
- Solicitação explícita de permissão para captura via MediaProjection.
- Serviço em primeiro plano declarado como `mediaProjection`.
- Configuração inicial alvo: 30 FPS, máxima precisão, painel completo.

## O que ainda NÃO está implementado
- `VirtualDisplay` / `ImageReader` e pipeline de quadros.
- Modelo de visão computacional / TensorFlow Lite.
- Janela flutuante com radar e indicadores.
- Detecção real de inimigos, projéteis ou trajetórias.

O projeto não controla o jogo, não injeta toques e não dispara automaticamente. 30 FPS é uma meta a medir, não uma garantia; implemente limitação adaptativa para temperatura e bateria.

## Abrir
Abra a pasta `BrawlAI` no Android Studio (versão recente), aguarde a sincronização do Gradle e compile em um aparelho/emulador Android. O APK ainda precisa ser compilado no Android Studio; este pacote contém o código-fonte inicial, não um APK pronto.
