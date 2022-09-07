```
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": {
          "type": "grafana",
          "uid": "-- Grafana --"
        },
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "target": {
          "limit": 100,
          "matchAny": false,
          "tags": [],
          "type": "dashboard"
        },
        "type": "dashboard"
      }
    ]
  },
  "editable": false,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "id": 2,
  "links": [],
  "liveNow": false,
  "panels": [
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "id": 42,
      "panels": [],
      "title": "Instances Health",
      "type": "row"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 3,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "stepBefore",
            "lineWidth": 3,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          },
          "unit": "none"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 9,
        "w": 18,
        "x": 0,
        "y": 1
      },
      "id": 36,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesOk",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesOk) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Total Instances",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 6,
        "x": 18,
        "y": 1
      },
      "id": 37,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesOk",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesOk) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "OK",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "super-light-blue",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 0,
        "y": 10
      },
      "id": 48,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesUnknown",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesUnknown) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Unknown",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "purple",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 4,
        "y": 10
      },
      "id": 38,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesInfo",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesInfo) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Info",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-blue",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 8,
        "y": 10
      },
      "id": 44,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesPending",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesPending) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Pending",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "semi-dark-yellow",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 12,
        "y": 10
      },
      "id": 45,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesWarning",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesWarning) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Warning",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "orange",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 16,
        "y": 10
      },
      "id": 46,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesDegraded",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesDegraded) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Degraded",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "red",
                "value": 1
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "edge-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "production-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production 16"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backed"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "staging-backend-node16"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 9,
        "w": 4,
        "x": 20,
        "y": 10
      },
      "id": 47,
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "key": "Q-befc3750-0d74-47c2-8e52-79cd4820a690-0",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "EnvironmentHealth",
          "metricQueryType": 1,
          "namespace": "AWS/ElasticBeanstalk",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ElasticBeanstalk",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "ASC",
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "InstancesSevere",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "production-send"
                  },
                  "property": {
                    "name": "EnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(InstancesSevere) FROM \"AWS/ElasticBeanstalk\" WHERE EnvironmentName != 'production-send' GROUP BY EnvironmentName",
          "statistic": "Average"
        }
      ],
      "title": "Severe",
      "transparent": true,
      "type": "stat"
    },
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 19
      },
      "id": 6,
      "panels": [],
      "title": "Memory Usage",
      "type": "row"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisGridShow": true,
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "linear",
            "lineStyle": {
              "fill": "solid"
            },
            "lineWidth": 2,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "line"
            }
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "#EAB839",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 15,
        "w": 24,
        "x": 0,
        "y": 20
      },
      "id": 3,
      "options": {
        "legend": {
          "calcs": [
            "max"
          ],
          "displayMode": "table",
          "placement": "right",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "CPU usage by instances",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "mem_used_percent",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(mem_used_percent) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId",
          "statistic": "Sum"
        }
      ],
      "title": "Average RAM Usage Percentage By Instances",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "axisSoftMin": 2,
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 10,
            "gradientMode": "opacity",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "linear",
            "lineWidth": 3,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "line"
            }
          },
          "decimals": 2,
          "mappings": [],
          "max": 100,
          "min": 0,
          "thresholds": {
            "mode": "percentage",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 19,
        "x": 0,
        "y": 35
      },
      "id": 4,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": false
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "Average",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "mem_used_percent",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(mem_used_percent) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "Average RAM Usage Percentage",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 5,
        "x": 19,
        "y": 35
      },
      "id": 2,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "text": {},
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "mem_used_percent",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(mem_used_percent) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "Average RAM Usage",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "axisSoftMin": 2,
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 10,
            "gradientMode": "opacity",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "linear",
            "lineWidth": 3,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "line"
            }
          },
          "decimals": 2,
          "mappings": [],
          "max": 100,
          "min": 0,
          "thresholds": {
            "mode": "percentage",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 14,
        "x": 0,
        "y": 45
      },
      "id": 23,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": false
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "Average",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "swap_used_percent",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(swap_used_percent) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "Average SWAP Usage Percentage",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "decbytes"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 5,
        "x": 14,
        "y": 45
      },
      "id": 24,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "text": {},
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "swap_free",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(swap_free) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "SWAP Free",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue",
                "value": null
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "decbytes"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 5,
        "x": 19,
        "y": 45
      },
      "id": 26,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "text": {},
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "swap_used",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(swap_used) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "SWAP Used",
      "type": "stat"
    },
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 55
      },
      "id": 8,
      "panels": [],
      "title": "HTTP",
      "type": "row"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisGridShow": false,
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "smooth",
            "lineWidth": 3,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_2xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_504"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_499"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_4xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-green",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_5xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-red",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 16,
        "w": 21,
        "x": 0,
        "y": 56
      },
      "id": 34,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "table",
          "placement": "right",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^2/\n| stats count(statusCode) as HTTP_2xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "2xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/\n| stats count(statusCode) as HTTP_5xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "5xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /499/\n| stats count(statusCode) as HTTP_499 by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "499",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^4/\n| stats count(statusCode) as HTTP_4xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "4xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^504/\n| stats count(statusCode) as HTTP_504 by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "504",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        }
      ],
      "title": "Nginx Responses (Production 12)",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "percentage",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "Edge Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "#B877D9",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Production Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Staging Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "orange",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 16,
        "w": 3,
        "x": 21,
        "y": 56
      },
      "id": 35,
      "options": {
        "colorMode": "background",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Production",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Staging",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Edge",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Nginx 12 Responses",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisGridShow": false,
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "smooth",
            "lineWidth": 3,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_2xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_504"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_499"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_4xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-green",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "HTTP_5xx"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "dark-red",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 16,
        "w": 21,
        "x": 0,
        "y": 72
      },
      "id": 58,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "table",
          "placement": "right",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^2/\n| stats count(statusCode) as HTTP_2xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "2xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/\n| stats count(statusCode) as HTTP_5xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "5xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /499/\n| stats count(statusCode) as HTTP_499 by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "499",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^4/\n| stats count(statusCode) as HTTP_4xx by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "4xx",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^504/\n| stats count(statusCode) as HTTP_504 by bin(15m)",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "504",
          "region": "default",
          "statsGroups": [
            "bin(15m)"
          ]
        }
      ],
      "title": "Nginx Responses (Production 16)",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "percentage",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "Edge Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "#B877D9",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Production Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Staging Responses"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "orange",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 16,
        "w": 3,
        "x": 21,
        "y": 72
      },
      "id": 57,
      "options": {
        "colorMode": "background",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Production",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Staging",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @message | stats count(@message) as Responses",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Edge",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Nginx 16 Responses",
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 11,
        "w": 6,
        "x": 0,
        "y": 88
      },
      "id": 15,
      "options": {
        "footer": {
          "enablePagination": false,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 1,
        "showHeader": true,
        "sortBy": [
          {
            "desc": true,
            "displayName": "count(*)"
          }
        ]
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Production Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/ OR statusCode like /^2/\n| stats count(*) by statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "statusCode"
          ]
        }
      ],
      "title": "HTTP Responses Overview",
      "type": "table"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "route"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 708
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "statusCode"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 123
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 11,
        "w": 18,
        "x": 6,
        "y": 88
      },
      "id": 14,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 0,
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Production Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @message\n| parse @message '* - - [*] \"*\" * * \"*\" \"*\" \"*\"' as ip, timestamp, route, statusCode, responseTime, a, b, c\n| filter statusCode like /^5/ OR statusCode like /^4/\n| stats count(*) by route, statusCode\n| sort statusCode desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": [
            "route",
            "statusCode"
          ]
        }
      ],
      "title": "HTTP Error Responses",
      "type": "table"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "@logStream"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 169
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Time"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 159
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 15,
        "w": 24,
        "x": 0,
        "y": 99
      },
      "id": 12,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 0,
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Staging Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Production Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Staging Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Edge Web Stdout",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Web Stdout",
      "type": "table"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "Time"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 154
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "@logStream"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 159
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 0,
        "y": 114
      },
      "id": 10,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 1,
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Nginx Access Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Production Nginx Access Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Staging Nginx Access Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/access.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Edge Nginx Access Log",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Nginx Access Logs",
      "type": "table"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "Time"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 154
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "@logStream"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 158
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 11,
        "w": 12,
        "x": 12,
        "y": 114
      },
      "id": 11,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 0,
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Nginx Error Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backed/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Staging Nginx Error Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Nginx Error Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend-node16/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Production Nginx Error Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/staging-backend-node16/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Staging Nginx Error Log",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| sort @timestamp desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend-node16/var/log/nginx/error.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 16 Edge Nginx Error Log",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Nginx Error Logs",
      "type": "table"
    },
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 125
      },
      "id": 50,
      "panels": [],
      "title": "Load Balancers",
      "type": "row"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "smooth",
            "lineWidth": 2,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-ZDD0W7H3WDW6/ad51ad40032a6951"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-LEG27ZC1TNJH/b3e7077862288cbe"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "semi-dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-15K5K6FE45A4O/473a4c11bf00a9a0"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-16SVSWXIG0PDA/024592c96e06f952"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "yellow",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 7,
        "w": 18,
        "x": 0,
        "y": 126
      },
      "id": 53,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "hide": false,
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "",
          "metricQueryType": 1,
          "namespace": "AWS/ApplicationELB",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ApplicationELB",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "TargetResponseTime",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-grafana-production/d7bbdc723db19226"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-retool-alb-staging/908786ff66920eba"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(TargetResponseTime) FROM \"AWS/ApplicationELB\" WHERE LoadBalancer != 'app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d' AND LoadBalancer != 'app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209' AND LoadBalancer != 'app/vault-grafana-production/d7bbdc723db19226' AND LoadBalancer != 'app/vault-retool-alb-staging/908786ff66920eba' AND LoadBalancer != 'app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c' GROUP BY LoadBalancer",
          "statistic": "Average"
        }
      ],
      "title": "Average Target Response Time",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          },
          "unit": "s"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-ZDD0W7H3WDW6/ad51ad40032a6951"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-LEG27ZC1TNJH/b3e7077862288cbe"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "semi-dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-15K5K6FE45A4O/473a4c11bf00a9a0"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-16SVSWXIG0PDA/024592c96e06f952"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "yellow",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 7,
        "w": 6,
        "x": 18,
        "y": 126
      },
      "id": 54,
      "options": {
        "colorMode": "value",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "auto",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "",
          "metricQueryType": 1,
          "namespace": "AWS/ApplicationELB",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ApplicationELB",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "TargetResponseTime",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-grafana-production/d7bbdc723db19226"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-retool-alb-staging/908786ff66920eba"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(TargetResponseTime) FROM \"AWS/ApplicationELB\" WHERE LoadBalancer != 'app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d' AND LoadBalancer != 'app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209' AND LoadBalancer != 'app/vault-grafana-production/d7bbdc723db19226' AND LoadBalancer != 'app/vault-retool-alb-staging/908786ff66920eba' AND LoadBalancer != 'app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c' GROUP BY LoadBalancer",
          "statistic": "Average"
        }
      ],
      "transparent": true,
      "type": "stat"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "smooth",
            "lineWidth": 2,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-15K5K6FE45A4O/473a4c11bf00a9a0"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-LEG27ZC1TNJH/b3e7077862288cbe"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "semi-dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-ZDD0W7H3WDW6/ad51ad40032a6951"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-16SVSWXIG0PDA/024592c96e06f952"
            },
            "properties": [
              {
                "id": "color",
                "value": {
                  "fixedColor": "yellow",
                  "mode": "fixed"
                }
              },
              {
                "id": "displayName",
                "value": "Staging"
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 8,
        "w": 18,
        "x": 0,
        "y": 133
      },
      "id": 55,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "",
          "metricQueryType": 1,
          "namespace": "AWS/ApplicationELB",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ApplicationELB",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "ActiveConnectionCount",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-grafana-production/d7bbdc723db19226"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-retool-alb-staging/908786ff66920eba"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(ActiveConnectionCount) FROM \"AWS/ApplicationELB\" WHERE LoadBalancer != 'app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d' AND LoadBalancer != 'app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209' AND LoadBalancer != 'app/vault-grafana-production/d7bbdc723db19226' AND LoadBalancer != 'app/vault-retool-alb-staging/908786ff66920eba' AND LoadBalancer != 'app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c' GROUP BY LoadBalancer",
          "statistic": "Average"
        }
      ],
      "title": "Active Connection Count",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "description": "",
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green",
                "value": null
              }
            ]
          },
          "unit": "none"
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-15K5K6FE45A4O/473a4c11bf00a9a0"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Edge"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "purple",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-LEG27ZC1TNJH/b3e7077862288cbe"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging 16"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "semi-dark-orange",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-ZDD0W7H3WDW6/ad51ad40032a6951"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Production"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "blue",
                  "mode": "fixed"
                }
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "app/awseb-AWSEB-16SVSWXIG0PDA/024592c96e06f952"
            },
            "properties": [
              {
                "id": "displayName",
                "value": "Staging"
              },
              {
                "id": "color",
                "value": {
                  "fixedColor": "yellow",
                  "mode": "fixed"
                }
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 8,
        "w": 6,
        "x": 18,
        "y": 133
      },
      "id": 56,
      "options": {
        "colorMode": "value",
        "graphMode": "none",
        "justifyMode": "auto",
        "orientation": "auto",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "",
          "metricQueryType": 1,
          "namespace": "AWS/ApplicationELB",
          "period": "",
          "queryMode": "Metrics",
          "refId": "A",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "AWS/ApplicationELB",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "select": {
              "name": "SUM",
              "parameters": [
                {
                  "name": "ActiveConnectionCount",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-grafana-production/d7bbdc723db19226"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/vault-retool-alb-staging/908786ff66920eba"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                },
                {
                  "operator": {
                    "name": "!=",
                    "value": "app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c"
                  },
                  "property": {
                    "name": "LoadBalancer",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT SUM(ActiveConnectionCount) FROM \"AWS/ApplicationELB\" WHERE LoadBalancer != 'app/awseb-AWSEB-J041OIOSK8XC/8706a07099c7dd3d' AND LoadBalancer != 'app/awseb-AWSEB-3R9P9U7SRG7V/028b0be4b664b209' AND LoadBalancer != 'app/vault-grafana-production/d7bbdc723db19226' AND LoadBalancer != 'app/vault-retool-alb-staging/908786ff66920eba' AND LoadBalancer != 'app/awseb-AWSEB-NMOAQ787V92J/c5f008ace7dfe47c' GROUP BY LoadBalancer",
          "statistic": "Average"
        }
      ],
      "transparent": true,
      "type": "stat"
    },
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 141
      },
      "id": 18,
      "panels": [],
      "title": "CPU Usage",
      "type": "row"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "palette-classic"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisGridShow": true,
            "axisLabel": "",
            "axisPlacement": "auto",
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 0,
            "gradientMode": "none",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "linear",
            "lineStyle": {
              "fill": "solid"
            },
            "lineWidth": 2,
            "pointSize": 6,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "off"
            }
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue"
              },
              {
                "color": "yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 15,
        "w": 24,
        "x": 0,
        "y": 142
      },
      "id": 16,
      "options": {
        "legend": {
          "calcs": [
            "max"
          ],
          "displayMode": "table",
          "placement": "right",
          "showLegend": true
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "CPU usage by instances",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "cpu_usage_active",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(cpu_usage_active) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId",
          "statistic": "Sum"
        }
      ],
      "title": "Average CPU Usage By Instances",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "axisCenteredZero": false,
            "axisColorMode": "text",
            "axisLabel": "",
            "axisPlacement": "auto",
            "axisSoftMin": 2,
            "barAlignment": 0,
            "drawStyle": "line",
            "fillOpacity": 10,
            "gradientMode": "opacity",
            "hideFrom": {
              "legend": false,
              "tooltip": false,
              "viz": false
            },
            "lineInterpolation": "linear",
            "lineWidth": 3,
            "pointSize": 5,
            "scaleDistribution": {
              "type": "linear"
            },
            "showPoints": "auto",
            "spanNulls": false,
            "stacking": {
              "group": "A",
              "mode": "none"
            },
            "thresholdsStyle": {
              "mode": "line"
            }
          },
          "decimals": 2,
          "mappings": [],
          "max": 100,
          "min": 0,
          "thresholds": {
            "mode": "percentage",
            "steps": [
              {
                "color": "blue"
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 19,
        "x": 0,
        "y": 157
      },
      "id": 20,
      "options": {
        "legend": {
          "calcs": [],
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": false
        },
        "tooltip": {
          "mode": "single",
          "sort": "none"
        }
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "Average",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "CPU usage by instances",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "cpu_usage_active",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(cpu_usage_active) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "Average CPU Usage",
      "transparent": true,
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "decimals": 2,
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "blue"
              },
              {
                "color": "dark-yellow",
                "value": 50
              },
              {
                "color": "dark-orange",
                "value": 75
              },
              {
                "color": "dark-red",
                "value": 90
              }
            ]
          },
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 5,
        "x": 19,
        "y": 157
      },
      "id": 19,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "horizontal",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "text": {},
        "textMode": "auto"
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "dimensions": {},
          "expression": "",
          "id": "",
          "label": "",
          "matchExact": true,
          "metricEditorMode": 0,
          "metricName": "mem_used_percent",
          "metricQueryType": 1,
          "namespace": "CWAgent",
          "period": "",
          "queryMode": "Metrics",
          "refId": "Average CPU Usage",
          "region": "default",
          "sql": {
            "from": {
              "property": {
                "name": "CWAgent",
                "type": "string"
              },
              "type": "property"
            },
            "groupBy": {
              "expressions": [
                {
                  "property": {
                    "name": "InstanceId",
                    "type": "string"
                  },
                  "type": "groupBy"
                }
              ],
              "type": "and"
            },
            "orderBy": {
              "name": "AVG",
              "type": "function"
            },
            "orderByDirection": "DESC",
            "select": {
              "name": "AVG",
              "parameters": [
                {
                  "name": "cpu_usage_active",
                  "type": "functionParameter"
                }
              ],
              "type": "function"
            },
            "where": {
              "expressions": [
                {
                  "operator": {
                    "name": "=",
                    "value": "$environment"
                  },
                  "property": {
                    "name": "AWSEBEnvironmentName",
                    "type": "string"
                  },
                  "type": "operator"
                }
              ],
              "type": "and"
            }
          },
          "sqlExpression": "SELECT AVG(cpu_usage_active) FROM CWAgent WHERE AWSEBEnvironmentName = '$environment' GROUP BY InstanceId ORDER BY AVG() DESC",
          "statistic": "Sum"
        }
      ],
      "title": "Average CPU Usage",
      "type": "stat"
    },
    {
      "collapsed": false,
      "gridPos": {
        "h": 1,
        "w": 24,
        "x": 0,
        "y": 167
      },
      "id": 28,
      "panels": [],
      "title": "Logins",
      "type": "row"
    },
    {
      "datasource": {
        "type": "mysql",
        "uid": "yntTzTWVz"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "timestamp"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 186
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 14,
        "w": 8,
        "x": 0,
        "y": 168
      },
      "id": 30,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "mysql",
            "uid": "yntTzTWVz"
          },
          "format": "table",
          "group": [],
          "metricColumn": "none",
          "rawQuery": true,
          "rawSql": "SELECT timestamp, user FROM logs WHERE action = \"initiate login\" ORDER BY timestamp DESC LIMIT 100",
          "refId": "100 Successful Logins",
          "select": [
            [
              {
                "params": [
                  "version"
                ],
                "type": "column"
              }
            ]
          ],
          "table": "approval_state",
          "timeColumn": "createdAt",
          "timeColumnType": "timestamp",
          "where": [
            {
              "name": "$__timeFilter",
              "params": [],
              "type": "macro"
            }
          ]
        }
      ],
      "title": "Recent 100 Login Attempts (Production)",
      "type": "table"
    },
    {
      "datasource": {
        "type": "mysql",
        "uid": "yntTzTWVz"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "timestamp"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 186
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 14,
        "w": 8,
        "x": 8,
        "y": 168
      },
      "id": 32,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "mysql",
            "uid": "yntTzTWVz"
          },
          "format": "table",
          "group": [],
          "metricColumn": "none",
          "rawQuery": true,
          "rawSql": "SELECT timestamp, user FROM logs WHERE action = \"successful login\" ORDER BY timestamp DESC LIMIT 100",
          "refId": "100 Successful Logins",
          "select": [
            [
              {
                "params": [
                  "version"
                ],
                "type": "column"
              }
            ]
          ],
          "table": "approval_state",
          "timeColumn": "createdAt",
          "timeColumnType": "timestamp",
          "where": [
            {
              "name": "$__timeFilter",
              "params": [],
              "type": "macro"
            }
          ]
        }
      ],
      "title": "Recent 100 Successful Logins (Production)",
      "type": "table"
    },
    {
      "datasource": {
        "type": "mysql",
        "uid": "yntTzTWVz"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "timestamp"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 186
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 14,
        "w": 8,
        "x": 16,
        "y": 168
      },
      "id": 33,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "mysql",
            "uid": "yntTzTWVz"
          },
          "format": "table",
          "group": [],
          "metricColumn": "none",
          "rawQuery": true,
          "rawSql": "SELECT timestamp, user FROM logs WHERE action = \"apikey generate\" ORDER BY timestamp DESC LIMIT 50",
          "refId": "100 Successful Logins",
          "select": [
            [
              {
                "params": [
                  "version"
                ],
                "type": "column"
              }
            ]
          ],
          "table": "approval_state",
          "timeColumn": "createdAt",
          "timeColumnType": "timestamp",
          "where": [
            {
              "name": "$__timeFilter",
              "params": [],
              "type": "macro"
            }
          ]
        }
      ],
      "title": "Recent 50 Generated API Keys (Production)",
      "type": "table"
    },
    {
      "datasource": {
        "type": "cloudwatch",
        "uid": "XXTWzvM4z"
      },
      "fieldConfig": {
        "defaults": {
          "custom": {
            "align": "auto",
            "displayMode": "auto",
            "filterable": true,
            "inspect": false
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": [
          {
            "matcher": {
              "id": "byName",
              "options": "@logStream"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 169
              }
            ]
          },
          {
            "matcher": {
              "id": "byName",
              "options": "Time"
            },
            "properties": [
              {
                "id": "custom.width",
                "value": 177
              }
            ]
          }
        ]
      },
      "gridPos": {
        "h": 16,
        "w": 24,
        "x": 0,
        "y": 182
      },
      "id": 31,
      "options": {
        "footer": {
          "enablePagination": true,
          "fields": "",
          "reducer": [
            "sum"
          ],
          "show": false
        },
        "frameIndex": 1,
        "showHeader": true,
        "sortBy": []
      },
      "pluginVersion": "9.1.1",
      "targets": [
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| filter @message LIKE /auth\\/passwordless/\n| sort @timestamp desc",
          "hide": false,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/production-backend/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Production Web Stdout",
          "region": "default",
          "statsGroups": []
        },
        {
          "datasource": {
            "type": "cloudwatch",
            "uid": "XXTWzvM4z"
          },
          "expression": "fields @timestamp, @logStream, @message\n| filter @message LIKE /auth\\/passwordless\\/complete/\n| sort @timestamp desc",
          "hide": true,
          "id": "",
          "logGroupNames": [
            "/aws/elasticbeanstalk/edge-backend/var/log/web.stdout.log"
          ],
          "namespace": "AWS/ElasticBeanstalk",
          "queryMode": "Logs",
          "refId": "Node 12 Edge Web Stdout",
          "region": "default",
          "statsGroups": []
        }
      ],
      "title": "Password Initiate/Complete",
      "type": "table"
    }
  ],
  "refresh": false,
  "schemaVersion": 37,
  "style": "dark",
  "tags": [
    "Node 12",
    "Node 16"
  ],
  "templating": {
    "list": [
      {
        "current": {
          "selected": true,
          "text": "production-backend",
          "value": "production-backend"
        },
        "hide": 0,
        "includeAll": false,
        "multi": false,
        "name": "environment",
        "options": [
          {
            "selected": true,
            "text": "production-backend",
            "value": "production-backend"
          },
          {
            "selected": false,
            "text": "production-backend-node16",
            "value": "production-backend-node16"
          },
          {
            "selected": false,
            "text": "edge-backend",
            "value": "edge-backend"
          },
          {
            "selected": false,
            "text": "edge-backend-node16",
            "value": "edge-backend-node16"
          },
          {
            "selected": false,
            "text": "staging-backed",
            "value": "staging-backed"
          },
          {
            "selected": false,
            "text": "staging-backend-node16",
            "value": "staging-backend-node16"
          }
        ],
        "query": "production-backend,production-backend-node16,edge-backend,edge-backend-node16,staging-backed,staging-backend-node16",
        "queryValue": "",
        "skipUrlSync": false,
        "type": "custom"
      }
    ]
  },
  "time": {
    "from": "now-3h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "Engineering Dashboard",
  "uid": "E6MiNSG4z",
  "version": 219,
  "weekStart": ""
}
```