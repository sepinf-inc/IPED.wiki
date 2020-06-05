#Web API

GET sources/ - listagem de sources (HD previamente processado pelo IPED)

GET sources/{sourceID}/ - caminhos do source

POST docs/ [[sourceID,docID],...] - propriedades de vários documentos

GET docs/{sourceID}/ - listagem de ids de documentos

GET docs/{sourceID}/{docID}/ - propriedades do documento em JSON

GET docs/{sourceID}/{docID}/content - documento original

GET docs/{sourceID}/{docID}/text - documento convertido para txt

GET search/{sourceID}/?q={q}&source={source1}&source={...sourceN} - listagem de ids encontrados na busca
