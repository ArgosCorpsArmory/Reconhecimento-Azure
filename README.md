# Reconhecimento-Azure


Projeto de reconhecimento sobre Azure Speech Studio e Language Studio.

Assistidas as aulas e realizados testes básicos de transcrição, análise de intenção e extração de entidades.

Observações: áudio limpo funciona bem, ruído reduz acurácia; mais exemplos melhoram o modelo.


Variáveis de ambiente configuradas:

AZURE_SPEECH_KEY
AZURE_SPEECH_REGION
AZURE_LANGUAGE_KEY
AZURE_LANGUAGE_ENDPOINT

Resultados Observados:

Transcrições funcionam bem com áudio limpo.
Ruído reduz a qualidade da transcrição.
Classificação de intenção básica acerta quando os exemplos são claros e repetidos.
Entidades simples são extraídas, entidades parecidas causam confusão.

Usar pequenas amostragens trouxe maior benefício do que situações mais complexas para os treinamentos iniciais.
