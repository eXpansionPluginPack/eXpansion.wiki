### exp-error Template

``` 
{
  "order": 0,
  "template": "expansion-error-*",
  "settings": {
    "index.number_of_replicas": "1",
    "index.number_of_shards": "1"
  },
  "mappings": {
    "servers": {
      "properties": {
        "error_stack": {
          "type": "string",
          "fields": {
            "raw": {
              "type": "string",
              "index": "not_analyzed"
            }
          }
        },
        "error_msg": {
          "type": "string"
        },
        "error_file": {
          "type": "string",
          "fields": {
            "raw": {
              "type": "string",
              "index": "not_analyzed"
            }
          }
        },
        "plugins": {
          "type": "string",
          "fields": {
            "raw": {
              "type": "string",
              "index": "not_analyzed"
            }
          }
        }
      }
    }
  },
  "aliases": {}
} 
```

### exp-ping Template
``` 
curl -XPUT 'localhost:9200/_template/expansion_ping_1?pretty' -H 'Content-Type: application/json' -d'
{
  "order": 0,
  "template": "expansion-ping-*",
  "settings": {
    "index.number_of_replicas": "1",
    "index.number_of_shards": "1"
  },
  "mappings": {
    "servers": {
      "properties": {
        "plugins": {
          "type": "string",
          "fields": {
            "raw": {
              "type": "string",
              "index": "not_analyzed"
            }
          }
        },
	"version": {
	    "type": "keyword"
	},
	"country": {
	    "type": "keyword"
	},
	"game": {
	    "type": "keyword"
	},
	"mysql_version": {
	    "type": "keyword"
	},
	"title": {
	    "type": "keyword"
	},
	"mode": {
	    "type": "keyword"
	}
      }
    }
  },
  "aliases": {}
}
'
``` 