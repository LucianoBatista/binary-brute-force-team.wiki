# Arquitetura Multi-Agentes

A plataforma ArcoSTEM utiliza uma arquitetura moderna baseada em **multi-agentes**, permitindo interpretar questões complexas e gerar visualizações adequadas — sejam elas estáticas ou animadas.

---

# 🧠 Visão Geral

A arquitetura é composta pelos seguintes módulos principais:

### 1. Input (PDF ou Imagem)
O usuário envia um arquivo contendo a questão. O sistema aplica OCR e pré-processamento.

### 2. Detector de Estaticidade
Determina se a visualização ideal é:
- **Estática** (diagramas, gráficos, moléculas, vetores)  
- **Dinâmica** (fenômenos variáveis no tempo, trajetórias, transformações químicas)

### 3. Detector de Intenção
Identifica:
- A área do conhecimento (Física / Química / Matemática)
- Se o usuário está pedindo **uma nova visualização** ou **uma iteração** em cima da imagem anterior

### 4. Mistura das Informações
Combina os resultados dos detectores para decidir:
- Qual agente gerar visualização
- Qual ferramenta usar
- Como estruturar o código da imagem/vídeo

### 5. Agente Estático & Agente Dinâmico
Os agentes responsáveis por:
- Gerar diagramas, gráficos e representações fixas  
- Criar animações (MP4) para fenômenos dependentes do tempo

### 6. Validador de Código
Garante que:
- O código gerado é válido  
- O conteúdo é correto para o contexto  
- A renderização ocorrerá sem erros  

### 7. Entrega + Iteração
O usuário recebe a imagem e pode:
- Pedir nova versão  
- Sugerir ajustes  
- Editar manualmente  


