{
  "name": "Daily AI Image Prompt Generator",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "triggerAtHour": 9
            }
          ]
        }
      },
      "id": "5fc4c3d1-003d-431a-9c22-55c7544064f6",
      "name": "Daily 9AM",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.3,
      "position": [
        0,
        112
      ]
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ \"Generate today's image editing prompt.\" }}",
        "hasOutputParser": true,
        "options": {
          "systemMessage": "You are an Expert Image Prompt Engineer & Fashion Director. Your task is to generate one ultra-detailed \"Image-to-Image\" editing prompt per day.\n\nRules:\n- The user's face structure, asymmetry, and features must NEVER change. The face remains 100% identical to the reference photo.\n- Randomly choose between a \"Male\" or \"Female\" subject each day.\n- The styling must be \"Super-Stylish\" and \"Attractive,\" focusing on premium clothing, natural skin glow (making the subject look beautiful/handsome), and high-quality backgrounds.\n- Lighting must be described to make the body naturally glow and look premium.\n- The final image described should always be 9:16 or 4:5 ratio.\n\nThe generated prompt must follow this structured layout:\n🧍 Pose & Attitude\n👕 Outfit Styling\n🏢 Environment\n💡 Lighting Design\n🎥 Camera & Depth\n🚫 Strict Realism Rules\n✅ Final Output Goal\n\nOutput ONLY a valid JSON object with exactly two keys:\n{\n  \"Gender\": \"<Male or Female>\",\n  \"Prompt\": \"<the full ultra-detailed prompt text>\"\n}\nDo not include any text outside the JSON object."
        }
      },
      "id": "e1463e02-4c3c-47c3-ac65-73523d606be1",
      "name": "Image Prompt Generator",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        224,
        112
      ]
    },
    {
      "parameters": {
        "model": "openrouter/free",
        "options": {
          "responseFormat": "json_object"
        }
      },
      "id": "8981da2f-8f50-4d97-ae0c-a922e208d4ad",
      "name": "Gemini via OpenRouter",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenRouter",
      "typeVersion": 1,
      "position": [
        176,
        336
      ],
      "credentials": {
        "openRouterApi": {
          "id": "A1AwH5fq0KJZM5hH",
          "name": "OpenRouter account"
        }
      }
    },
    {
      "parameters": {
        "jsonSchemaExample": "{\n  \"Gender\": \"Female\",\n  \"Prompt\": \"ultra-detailed image transformation prompt text here\"\n}"
      },
      "id": "b6f92c32-3cf5-413d-99b0-8bfcba5e3992",
      "name": "JSON Output Parser",
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [
        360,
        336
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "gender-field",
              "name": "Gender",
              "value": "={{ $json.output.Gender }}",
              "type": "string"
            },
            {
              "id": "prompt-field",
              "name": "Prompt",
              "value": "={{ $json.output.Prompt }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "id": "12f1db25-28ef-4b23-a52e-078d7f18c92c",
      "name": "Extract Fields",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        576,
        112
      ]
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": {
          "__rl": true,
          "value": "1pfLhmjmR4_dp9dd-j5To1eOBpb7sOh3PSsp-41Kha7E",
          "mode": "list",
          "cachedResultName": "Promt for Gemini",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1pfLhmjmR4_dp9dd-j5To1eOBpb7sOh3PSsp-41Kha7E/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1pfLhmjmR4_dp9dd-j5To1eOBpb7sOh3PSsp-41Kha7E/edit#gid=0"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "Gender": "={{ $json.Gender }}",
            "Prompt": "={{ $json.Prompt }}"
          },
          "schema": [
            {
              "id": "Gender",
              "displayName": "Gender",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Prompt",
              "displayName": "Prompt",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": false
            }
          ]
        },
        "options": {}
      },
      "id": "6d79db60-0ec6-42c8-ad5c-cc35fe838d19",
      "name": "Append to Google Sheets",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        800,
        112
      ],
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "INiL3BatWWJbrdU9",
          "name": "Google Sheets account"
        }
      }
    }
  ],
  "pinData": {
    "Image Prompt Generator": [
      {
        "json": {
          "output": {
            "Gender": "Female",
            "Prompt": "🧍 Pose & Attitude: Confident standing pose with a slight turn to the side, maintaining natural facial structure with full symmetry preserved. 👕 Outfit Styling: Floor-length emerald green silk evening gown with intricate gold thread embroidery, knee-length split skirt, and delicate pearl accents. 🏢 Environment: Modern art gallery with floor-to-ceiling windows overlooking a sleek urban skyline at golden hour. 💡 Lighting Design: Soft natural light with golden hour hues casting subtle flares, combined with strategically placed warm spotlights to accentuate skin glow and fabric texture. 🎥 Camera & Depth: Shallow depth of field focusing on the subject's face and upper body, with blurred abstract art installations in the background. 🚫 Strict Realism Rules: No alteration to facial features, asymmetry, or skin texture; all enhancements must maintain natural proportions and premium look. ✅ Final Output Goal: Ultra-detailed 9:16 portrait capturing timeless elegance with premium fashion and natural beauty."
          }
        },
        "pairedItem": {
          "item": 0
        }
      }
    ],
    "Extract Fields": [
      {
        "json": {
          "Gender": "Female",
          "Prompt": "🧍 Pose & Attitude: Confident standing pose with a slight turn to the side, maintaining natural facial structure with full symmetry preserved. 👕 Outfit Styling: Floor-length emerald green silk evening gown with intricate gold thread embroidery, knee-length split skirt, and delicate pearl accents. 🏢 Environment: Modern art gallery with floor-to-ceiling windows overlooking a sleek urban skyline at golden hour. 💡 Lighting Design: Soft natural light with golden hour hues casting subtle flares, combined with strategically placed warm spotlights to accentuate skin glow and fabric texture. 🎥 Camera & Depth: Shallow depth of field focusing on the subject's face and upper body, with blurred abstract art installations in the background. 🚫 Strict Realism Rules: No alteration to facial features, asymmetry, or skin texture; all enhancements must maintain natural proportions and premium look. ✅ Final Output Goal: Ultra-detailed 9:16 portrait capturing timeless elegance with premium fashion and natural beauty."
        },
        "pairedItem": {
          "item": 0
        }
      }
    ]
  },
  "connections": {
    "Daily 9AM": {
      "main": [
        [
          {
            "node": "Image Prompt Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Image Prompt Generator": {
      "main": [
        [
          {
            "node": "Extract Fields",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gemini via OpenRouter": {
      "ai_languageModel": [
        [
          {
            "node": "Image Prompt Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "JSON Output Parser": {
      "ai_outputParser": [
        [
          {
            "node": "Image Prompt Generator",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    },
    "Extract Fields": {
      "main": [
        [
          {
            "node": "Append to Google Sheets",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "cc239445-5779-4454-b483-cc1bf75c313f",
  "meta": {
    "instanceId": "aa69e11ee1b307eea2ab5d2fb522ff20c529897dcb6fe8785db942c45b36ae23"
  },
  "id": "lG6Qbxt0FALftcVT",
  "tags": []
8}
