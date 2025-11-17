# 📐 Spec – Reference Layout – Agent & Supervisor

## Purpose
Canonical working example of a full Agent + Supervisor desktop layout.
Use this as:
- Ground truth for widget wiring
- Reference for $STORE bindings
- Source for copy/paste patterns during patch mode

## 1. Agent and Supervisor Layout (Full JSON)

{
  "agent" : {
    "version" : "0.1.0",
    "appTitle" : "Agent Desk",
    "logo" : "https://media2.giphy.com/media/3o1c4w24KcqM8xEQ9d/200.gif",
    "taskPageIllustration": "https://media2.giphy.com/media/3o1c4w24KcqM8xEQ9d/200.gif",
    "stopNavigateOnAcceptTask" : false,
    "dragDropEnabled" : true,
    "notificationTimer" : 8,
    "maximumNotificationCount" : 3,
    "browserNotificationTimer" : 8,
    "wxmConfigured" : false,
    "desktopChatApp" : {
      "webexConfigured" : true
    },
    "area" : {
      "headless" : {
        "id" : "dw-headless",
        "widgets" : {
          "comp1" : {
            "comp" : "reset-widget",
            "script" : "https://cisco-cc-widget.prod.thriveglobal.com/react-widget-starter.js",
            "attributes" : {
              "agentId" : "$STORE.agent.agentId",
              "orgId" : "$STORE.agent.orgId",
              "agentSubStatus" : "$STORE.agent.subStatus"
            }
          }
        },
        "layout" : {
          "areas" : [
            [
              "comp1"
            ]
          ],
          "size" : {
            "cols" : [
              1
            ],
            "rows" : [
              1
            ]
          }
        }
      },
      "advancedHeader" : [
        {
          "comp" : "agentx-webex"
        },
        {
          "comp" : "ai-assistant"
        },
        {
          "comp" : "agentx-outdial"
        },
        {
          "comp" : "digital-outbound",
          "script" : "https://wc.imiengage.io/AIC/engage_aic.js",
          "attributes" : {
            "darkmode" : "$STORE.app.darkMode",
            "accessToken" : "$STORE.auth.accessToken",
            "orgId" : "$STORE.agent.orgId",
            "dataCenter" : "$STORE.app.datacenter",
            "emailCount" : "$STORE.agent.channels.emailCount",
            "socialCount" : "$STORE.agent.channels.socialCount"
          }
        },
        {
          "comp" : "voice-trigger-workflows",
          "attributes" : {
            "darkMode" : "$STORE.app.darkMode"
          },
          "properties" : {
            "taskMap" : "$STORE.agentContact.taskMap",
            "taskSelected" : "$STORE.agentContact.taskSelected",
            "configJSON" : [
              {
                "name" : "Update Salesforce Case and Notes",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "sf_caseUpdate"
                  },
                  {
                    "type" : "select",
                    "name" : "selection",
                    "label" : "Case Status",
                    "values" : [
                      "open",
                      "close"
                    ]
                  },
                  {
                    "type" : "input",
                    "name" : "message",
                    "label" : "Case Notes"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  }
                ]
              },
              {
                "name" : "Send Confirmation",
                "url" : "https://hooks.us.webexconnect.io/events/ZVA9UVMXBN",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "Shipment"
                  },
                  {
                    "type" : "select",
                    "name" : "confirmation",
                    "label" : "Confirmation",
                    "values" : [
                      "appointment",
                      "claim",
                      "shipment",
                      "tickets"
                    ]
                  },
                  {
                    "type" : "input",
                    "name" : "mobile",
                    "label" : "Mobile"
                  },
                  {
                    "type" : "select",
                    "name" : "status",
                    "label" : "Status",
                    "values" : [
                      "cancelled",
                      "confirmed",
                      "delayed",
                      "filed"
                    ]
                  },
                  {
                    "type" : "input",
                    "name" : "summary",
                    "label" : "Summary"
                  }
                ]
              },
              {
                "name" : "Send One Time Password",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "OTP"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  }
                ]
              },
              {
                "name" : "Verify with DUO Mobile",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "DUO"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  }
                ]
              },
              {
                "name" : "Send customer information",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "URL"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  },
                  {
                    "type" : "select",
                    "name" : "selection",
                    "label" : "Information To Send",
                    "values" : [
                      "video",
                      "website",
                      "current offer",
                      "information",
                      "instructions",
                      "mobile app"
                    ]
                  }
                ]
              },
              {
                "name" : "Escalation Message",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "Webex"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  },
                  {
                    "type" : "select",
                    "name" : "selection",
                    "label" : "Choose a Channel",
                    "values" : [
                      "informational",
                      "emergency",
                      "warning"
                    ]
                  },
                  {
                    "type" : "input",
                    "name" : "message",
                    "label" : "Send a message"
                  }
                ]
              },
              {
                "name" : "Video Escalate",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "VideoChat"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  }
                ]
              },
              {
                "name" : "Write Notes",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "assetid",
                    "value" : "12073009692"
                  },
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "writeNotes"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  },
                  {
                    "type" : "input",
                    "name" : "message",
                    "label" : "Message To Write"
                  }
                ]
              },
              {
                "name" : "Email Confirmation",
                "url" : "https://hooks.us.webexconnect.io/events/IQJ8IM9ZHP",
                "parameters" : [
                  {
                    "type" : "hidden",
                    "name" : "trigger name",
                    "value" : "Email Verification"
                  },
                  {
                    "type" : "hidden",
                    "name" : "channel",
                    "value" : "Voice"
                  },
                  {
                    "type" : "input",
                    "name" : "customerEmail",
                    "label" : "Email Address"
                  }
                ]
              },
              {
                "name" : "Schedule a Callback",
                "url" : "https://some-web-site.com/some-web-hook",
                "parameters" : [
                  {
                    "type" : "datetime",
                    "name" : "scheduledTime",
                    "label" : "Enter callback Date & Time"
                  }
                ]
              }
            ]
          },
          "script" : "https://storage.googleapis.com/wxcctoolkit-widgets/voice-trigger-workflows.js"
        },
        {
          "comp" : "agentx-preview-campaign",
          "properties" : {
            "isCampaignManagementEnabled" : "$STORE.agent.isCampaignManagementEnabled",
            "agentDbId" : "$STORE.agent.acqueonAgentId",
            "lcmUrl" : "$STORE.agent.lcmUrl",
            "agentDn" : "$STORE.agent.dnNumber",
            "isCallInProgress" : "$STORE.agentContact.isActiveCall",
            "outdialEntryPointId" : "$STORE.agent.outDialEp",
            "teamId" : "$STORE.agent.getAcqueonTeamId",
            "campaignManagerAdditionalInfo" : "$STORE.agent.campaignManagerAdditionalInfo",
            "orgId" : "$STORE.agent.orgId",
            "dialerProxyHost" : "$STORE.envVaribles.serviceUrls.dialerProxyHost",
            "isProgressiveCampaignEnabled" : "$STORE.app.featureFlags.isProgressiveCampaignEnabled"
          }
        },
        {
          "comp" : "agentx-notification"
        },
        {
          "comp" : "agentx-state-selector"
        }
      ],
      "panel" : {
        "comp" : "md-tabs",
        "attributes" : {
          "class" : "widget-tabs"
        },
        "children" : [
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT_TAB"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "span",
                "textContent" : "Customer Journey"
              }
            ]
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "customer-journey-widget",
                "script" : "https://journey-widget.webex.com",
                "attributes" : {
                  "logs-on" : "true",
                  "project-id" : "6516e547907a2248f30eaff4",
                  "template-id" : "journey-default-templateNoEvents",
                  "read-only-aliases" : "true",
                  "icon-data-url" : "https://wxcc-dem.glitch.me/icons.json",
                  "limit" : "20",
                  "time-frame" : "All",
                  "show-alias-icon" : "true",
                  "live-stream" : "true",
                  "condensed-view" : "true",
                  "user-search" : "true"
                },
                "properties" : {
                  "interactionData" : "$STORE.agentContact.taskSelected",
                  "bearerToken" : "$STORE.auth.accessToken",
                  "organizationId" : "$STORE.agent.orgId",
                  "dataCenter" : "$STORE.app.datacenter"
                },
                "wrapper" : {
                  "title" : "Customer Journey Widget",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            ]
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "WXM_JOURNEY_TAB"
                }
              }
            ],
            "visibility" : "WXM_JOURNEY"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "agentx-wc-cloudcherry-widget",
                "properties" : {
                  "userModel" : "$STORE.app.userModel",
                  "spaceId" : "",
                  "metricsId" : "",
                  "ani" : "$STORE.agentContact.taskSelected.ani",
                  "isDarkMode" : "$STORE.app.darkMode"
                },
                "wrapper" : {
                  "title" : "Customer Experience Journey",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            ],
            "visibility" : "WXM_JOURNEY"
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP_TAB"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          },
                    {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "RT_TRANSCRIPT_TAB"
                }
              }
            ],
            "visibility" : "RT_TRANSCRIPT"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "RT_TRANSCRIPT"
                }
              }
            ],
            "visibility" : "RT_TRANSCRIPT"
          },

          {
            "comp" : "md-tab",
            "textContent" : "Co-Browsing",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            }
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "surfly-widget",
                "script" : "https://storage.googleapis.com/wxcctoolkit-widgets/surfly-widget.js",
                "attributes" : {
                  "isDarkMode" : "$STORE.app.darkMode",
                  "agentName" : "$STORE.agent.agentName",
                  "agentEmailId" : "$STORE.agent.agentEmailId"
                },
                "wrapper" : {
                  "title" : "Surfly Console",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            ]
          }

        ]
      },
      "navigation" : [
        {
          "nav" : {
            "label" : "Customer Journey",
            "icon" : "https://static.thenounproject.com/png/508797-200.png",
            "iconType" : "other",
            "navigateTo" : "JDS",
            "align" : "top"
          },
          "page" : {
            "id" : "JDS",
            "widgets" : {
              "right" : {
                "comp" : "customer-journey-widget",
                "script" : "https://journey-widget.webex.com",
                "attributes" : {
                  "base-url" : "https://api-jds.prod-useast1.ciscowxdap.com",
                  "logs-on" : "true",
                  "project-id" : "6516e547907a2248f30eaff4",
                  "template-id" : "journey-default-templateNoEvents",
                  "read-only-aliases" : "true",
                  "icon-data-url" : "https://cdn.glitch.global/75cddc41-640c-45ee-a3c1-c757e456d4e2/icons5.json?v=1702672755389",
                  "limit" : "50",
                  "time-frame" : "All",
                  "enable-user-search" : "true",
                  "show-alias-icon" : "true",
                  "live-stream" : "true",
                  "condensed-view" : "true"
                },
                "properties" : {
                  "interactionData" : "$STORE.agentContact.taskSelected",
                  "bearerToken" : "$STORE.auth.accessToken",
                  "organizationId" : "$STORE.agent.orgId",
                  "dataCenter" : "$STORE.app.datacenter"
                },
                "wrapper" : {
                  "title" : "Customer Journey Widget",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "right"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
  "nav": {
    "label": "Tarek Agent services",
    "icon": "https://cdn.bfldr.com/ENSXS21L/at/vs4htqrbfxnhrqqq57k6kmh6/tools_black.svg?auto=webp&format=png",
    "iconType": "other",
    "navigateTo": "tarek-agent-services",
    "align": "top"
  },
  "page": {
    "id": "tarek-agent-services",
    "widgets": {
      "right": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://tarekagentservices.onrender.com"
        },
        "wrapper": {
          "title": "Tarek Agent services",
          "maximizeAreaName": "app-maximize-area"
        }
      }
    },
    "layout": {
      "areas": [["right"]],
      "size": { "cols": [1], "rows": [1] }
    }
  }
},

        {
          "nav" : {
            "label" : "Connection",
            "icon" : "company",
            "iconType" : "momentum",
            "navigateTo" : "Digital Demo",
            "align" : "top"
          },
          "page" : {
            "id" : "test",
            "widgets" : {
              "right" : {
                "comp" : "md-tabs",
                "children" : [
                  {
                    "comp" : "md-tab",
                    "textContent" : "Connected",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://www.webex.com/us/en/products/customer-experience/contact-center.html"
                        },
                        "wrapper" : {
                          "title" : "WxCC Website",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Solutions",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://www.webex.com/us/en/products/customer-experience/contact-center/customers.html"
                        },
                        "wrapper" : {
                          "title" : "Home",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      },
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://www.cisco.com/c/dam/en/us/products/collateral/contact-center/webex-contact-center-solution-brochure.pdf"
                        },
                        "wrapper" : {
                          "title" : "Home",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Quick Links",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://help.webex.com/en-us/contact"
                        },
                        "wrapper" : {
                          "title" : "Contact Info",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Support",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://help.webex.com/en-us/landing/ld-xsu6ys-ContactCenter/Administrator?type=complex&subTab=Webex-Contact-Center"
                        },
                        "wrapper" : {
                          "title" : "Help Center",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  }
                ]
              },
              "left" : {
                "comp" : "agentx-wc-iframe",
                "attributes" : {
                  "src" : "https://www.google.com/search?igu=1&ei=&q=WxCC what's new"
                },
                "wrapper" : {
                  "title" : "Google",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left",
                  "right"
                ],
                [
                  "left",
                  "right"
                ]
              ],
              "size" : {
                "cols" : [
                  1,
                  1
                ],
                "rows" : [
                  1,
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Co-Browsing",
            "icon" : "https://qaemailmedia.s3.amazonaws.com/348e2d9f-90b3-4dc7-b737-081bc8cbfcbe/7213251_3997020172948318.png",
            "iconType" : "other",
            "navigateTo" : "cobrowse",
            "align" : "top"
          },
          "page" : {
            "id" : "cobrowse",
            "widgets" : {
              "console" : {
                "comp" : "surfly-widget",
                "script" : "https://storage.googleapis.com/wxcctoolkit-widgets/surfly-widget.js",
                "attributes" : {
                  "isDarkMode" : "$STORE.app.darkMode",
                  "agentName" : "$STORE.agent.agentName",
                  "agentEmailId" : "$STORE.agent.agentEmailId"
                },
                "wrapper" : {
                  "title" : "Surfly Console",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "console"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "One Time Password Widget",
            "icon" : "https://qaemailmedia.s3.amazonaws.com/348e2d9f-90b3-4dc7-b737-081bc8cbfcbe/otp(1)_1343444013631934.png",
            "iconType" : "other",
            "navigateTo" : "OTP",
            "align" : "top"
          },
          "page" : {
            "id" : "OTP",
            "widgets" : {
              "right" : {
                "comp" : "gurue-otp-component",
                "attributes" : {
                  "api-key" : "XXXXXX"
                },
                "script" : "https://wxcc-widgets.s3-us-west-1.amazonaws.com/index.js",
                "properties" : {
                  "agentId" : "$STORE.agent.agentId",
                  "agentDnNumber" : "$STORE.agent.dnNumber",
                  "userModel" : "$STORE.app.userModel",
                  "cadVariables" : "$STORE.agent.cadVariables",
                  "teamId" : "$STORE.agent.teamName",
                  "isDarkMode" : "$STORE.app.darkMode",
                  "sendWebhook" : "https://hooks-us.imiconnect.io/events/M1VV3GU7D8",
                  "verifyWebhook" : "https://hooks-us.imiconnect.io/events/M1VV3GU7D8",
                  "statusWebhook" : "https://605971d2b11aba001745c273.mockapi.io/pkdemo/OTP?correlationid=",
                  "verifyTimeout" : 3000
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "right"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Webex WFO - Agent Profile",
            "icon" : "assign-host",
            "iconType" : "momentum",
            "navigateTo" : "WFO-Profile",
            "align" : "top"
          },
          "page" : {
            "id" : "iframe",
            "widgets" : {
              "left" : {
                "comp" : "agentx-wc-iframe",
                "attributes" : {
                  "src" : "https://cc-tsa-codex.web.app/v1-12/demo/agent-profile-dashboard.htm"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Webex WFO - Schedule",
            "icon" : "calendar-week",
            "iconType" : "momentum",
            "navigateTo" : "WFO-Schedule",
            "align" : "top"
          },
          "page" : {
            "id" : "iframe",
            "widgets" : {
              "left" : {
                "comp" : "agentx-wc-iframe",
                "attributes" : {
                  "src" : "https://cc-tsa-codex.web.app/v1-12/demo/mytime/index.html"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "eLearning Hub",
            "icon" : "https://london-mailmedia.s3.amazonaws.com/5eb65906-aa26-404d-8fd7-2ddbe5f04d7e/eLearningIconforWxCCAgentDesktop_v02_8074873596714320.png",
            "iconType" : "other",
            "navigateTo" : "cisco",
            "align" : "top"
          },
          "page" : {
            "id" : "Cisco CC",
            "widgets" : {
              "right" : {
                "comp" : "agentx-wc-iframe",
                "attributes" : {
                  "src" : "https://video.cisco.com/category/videos/contact-center_"
                },
                "wrapper" : {
                  "title" : "eLearning Hub",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "right"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Facilities",
            "icon" : "stored-info",
            "iconType" : "momentum",
            "navigateTo" : "facilities",
            "align" : "top"
          },
          "page" : {
            "id" : "googlemaps",
            "widgets" : {
              "comp1" : {
                "comp" : "md-tabs",
                "children" : [
                  {
                    "comp" : "md-tab",
                    "textContent" : "Google Maps",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2486.6673540982315!2d-0.4463243991928928!3d51.445902630938775!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x4876739343a97a73%3A0xf19da3749f968!2sCisco%20Systems%2C%209-11%20New%20Square%2C%20Feltham%20TW14%208HA!5e0!3m2!1sen!2suk!4v1674471372287!5m2!1sen!2suk"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Appointment Calendar",
                    "responsive" : false,
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://difficult-marshy-sushi.glitch.me/"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "DNA Spaces",
                    "responsive" : false,
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://workspaces.dnaspaces.eu/?token=e39970bc-5ecc-4a9f-a470-16305da15934#/dashboard"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "What 3 Words",
                    "responsive" : false,
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://what3words.com"
                        }
                      }
                    ]
                  }
                ]
              }
            },
            "layout" : {
              "areas" : [
                [
                  "comp1"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "CCBox Supervisor Controls",
            "icon" : "settings",
            "iconType" : "momentum",
            "navigateTo" : "gvars",
            "align" : "top"
          },
          "page" : {
            "id" : "gvars",
            "widgets" : {
              "comp1" : {
                "comp" : "bcg-supervisor-controls",
                "script" : "https://s3.eu-west-2.amazonaws.com/wxcc.howietee/supervisorControls.v0.4.US.js",
                "wrapper" : {
                  "title" : "CCBox Supervisor Controls",
                  "maximizeAreaName" : "app-maximize-area"
                },
                "properties" : {
                  "gvStr" : "cpalau",
                  "orgId" : "$STORE.agent.orgId",
                  "agentId" : "$STORE.agent.agentId",
                  "passPhrase" : "Q!D]]Z.lh]4X9(1j0mw{Ej21TZSRpC10",
                  "tokenSvcName" : "CarlesAWSWxCCToken"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "comp1"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
{
  "nav": {
    "label": "WebPage",
    "icon": "https://cdn.bfldr.com/ENSXS21L/at/wx77x3qwxh4gbmg6c74vm4bg/utilities_black.svg?auto=webp&format=png",
    "iconType": "other",
    "navigateTo": "WebPage",
    "align": "top"
  },
  "page": {
    "id": "BRP",
    "widgets": {
      "right": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://www.webex.com/us/en/products/customer-experience/contact-center.html"
        },
        "wrapper": {
          "title": "WebPage",
          "maximizeAreaName": "app-maximize-area"
        }
      }
    },
    "layout": {
      "areas": [
        [
          "right"
        ]
      ],
      "size": {
        "cols": [
          1
        ],
        "rows": [
          1
        ]
      }
    }
  }
}
,
{
  "nav": {
    "label": "WhatsAppv2",
    "icon": "https://firebasestorage.googleapis.com/v0/b/brandingtarek.appspot.com/o/whatsapp.png?alt=media&token=caafd215-14e7-4ebb-b0a8-a5de5cac67e8",
    "iconType": "other",
    "navigateTo": "WhatsAppv2",
    "align": "top"
  },
  "page": {
    "id": "WhatsAppv2",
    "widgets": {
      "comp1": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://whatsappouboundwidget.glitch.me/"
        }
      }
    },
    "layout": {
      "areas": [
        [
          "comp1"
        ]
      ],
      "size": {
        "cols": [
          1
        ],
        "rows": [
          1
        ]
      }
    }
  }
}
      ]
    }
  },
  "supervisor" : {
    "version" : "0.0.10",
    "appTitle" : "Supervisor Desktop",
    "logo" : "",
    "stopNavigateOnAcceptTask" : false,
    "dragDropEnabled" : true,
    "notificationTimer" : 8,
    "maximumNotificationCount" : 3,
    "browserNotificationTimer" : 8,
    "wxmConfigured" : true,
    "desktopChatApp" : {
      "webexConfigured" : true
    },
    "area" : {
      "advancedHeader" : [
        {
          "comp" : "agentx-webex"
        },
        {
          "comp" : "agentx-notification"
        }
      ],
      "panel" : {
        "comp" : "md-tabs",
        "attributes" : {
          "class" : "widget-tabs"
        },
        "children" : [
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT_TAB"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "span",
                "textContent" : "Customer Journey"
              }
            ]
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "customer-journey-widget",
                "script" : "https://journey-widget.webex.com",
                "attributes" : {
                  "tape-read-token" : "so=cctsa&sn=sandbox&ss=tape&sp=rw&se=2125-10-29T20:43:24.842Z&sk=USCCTSA&sig=H%2BsIKPszpwjUVxr%2BX%2BLcWOqkOQyBTQ1Tkel%2F1zz45no%3D",
                  "profile-read-token" : "so=cctsa&sn=sandbox&ss=profile&sp=rw&se=2125-10-29T20:20:27.017Z&sk=USCCTSA&sig=N9zlu9eN9YpdukC1AgQUJ96WMOwsPk1GqYjLur9PTc0%3D",
                  "profile-write-token" : "so=cctsa&sn=sandbox&ss=profile&sp=rw&se=2125-10-29T20:20:27.017Z&sk=USCCTSA&sig=N9zlu9eN9YpdukC1AgQUJ96WMOwsPk1GqYjLur9PTc0%3D",
                  "stream-read-token" : "so=cctsa&sn=sandbox&ss=stream&sp=rw&se=2125-10-29T20:44:47.040Z&sk=USCCTSA&sig=myektH2vtCcGmGxdxW%2BY8%2BKrLoFY7IXEqkpJWOetHO4%3D",
                  "base-url" : "https://jds-us1.cjaas.cisco.com",
                  "identity-read-token" : "so=cctsa&sn=sandbox&ss=idmt&sp=rw&se=2125-10-29T20:44:10.984Z&sk=USCCTSA&sig=c6VGX%2BV7uzfNwaxS5mhwkeT3KpLsdcMGHhJhf8oi9KE%3D",
                  "identity-write-token" : "so=cctsa&sn=sandbox&ss=idmt&sp=rw&se=2125-10-29T20:44:10.984Z&sk=USCCTSA&sig=c6VGX%2BV7uzfNwaxS5mhwkeT3KpLsdcMGHhJhf8oi9KE%3D",
                  "user-search" : "true",
                  "icon-data-path" : "https://wxcc-dem.glitch.me/icons.json",
                  "logs-on" : "true",
                  "collapse-timeline-section" : "false",
                  "collapse-profile-section" : "true",
                  "collapse-alias-section" : "true",
                  "limit" : "50",
                  "time-frame" : "All",
                  "live-stream" : "true"
                },
                "properties" : {
                  "interactionData" : "$STORE.agentContact.taskSelected"
                },
                "wrapper" : {
                  "title" : "Customer Journey Widget",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            ]
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "CONTACT_HISTORY_TAB"
                }
              }
            ]
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "CONTACT_HISTORY"
                }
              }
            ]
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP_TAB"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          }
        ]
      },
      "homepage" : {
        "nav" : {
          "label" : "$I18N.common.homePageLabel",
          "icon" : "home",
          "iconType" : "momentum",
          "navigateTo" : "home",
          "align" : "top"
        },
        "page" : {
          "id" : "landing",
          "pageHeader" : {
            "comp" : "div",
            "children" : [
              {
                "comp" : "page-title",
                "attributes" : {
                  "pageTitle" : "$STORE.page.getDefaultPageTitle"
                }
              }
            ],
            "attributes" : {
              "style" : "margin: 16px 0px 16px 16px"
            }
          },
          "useFlexLayout" : true,
          "pageSubHeader" : {
            "comp" : "div",
            "attributes" : {
              "style" : "display: flex; float:right;margin:16px 0px 16px 16px"
            },
            "children" : [
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.queueName",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-queue-filter",
                    "properties" : {
                      "selectedQueueList" : "$STORE.agent.selectedQueueList",
                      "managedQueues" : "$STORE.agent.managedQueues",
                      "isLoading" : "$STORE.agent.isManagedQueueLoading",
                      "isError" : "$STORE.agent.isManagedQueuesError"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;width:260px;"
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.channelType",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-channel-filter",
                    "properties" : {
                      "selectedChannelList" : "$STORE.agent.selectedChannelList"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-left:16px;width:260px; "
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.managedTeams",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-team-filter",
                    "properties" : {
                      "selectedTeamList" : "$STORE.agent.selectedTeamList",
                      "managedTeams" : "$STORE.agent.managedTeams",
                      "isLoading" : "$STORE.agent.isManagedTeamLoading",
                      "isError" : "$STORE.agent.isManagedTeamsError"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-left:16px;width:260px;"
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "agentx-more-actions-wrapper",
                    "properties" : {
                      "actionList" : [
                        {
                          "comp" : "agentx-wc-goto-analyzer"
                        }
                      ]
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-top: 20px;"
                }
              }
            ]
          },
          "widgets" : {
            "comp1" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "c04c307c-71fd-41f4-828f-a196f94ce08a"
              }
            },
            "comp2" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "bc3f908d-11fa-4f86-be9b-7edfe76eaa59"
              }
            },
            "comp3" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "3e4555a5-be23-46e6-8450-8ebf3f1c35e1"
              }
            },
            "comp4" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "2902a699-bf70-4568-afa1-6857db3e0dc4"
              }
            },
            "comp5" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "21716c3a-09a9-476a-bab1-5fbcff226ac6"
              }
            },
            "comp6" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "0136c56b-c40f-47a0-af1c-1a180db1fd64"
              }
            },
            "comp7" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "e5e19275-0465-4e8c-923d-c9c06002330f"
              }
            },
            "comp8" : {
              "comp" : "analyzer-widget",
              "width" : 6,
              "height" : 7,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "9d80a068-099c-48e3-b8a8-207eb38c47c5"
              }
            },
            "comp9" : {
              "comp" : "analyzer-widget",
              "width" : 6,
              "height" : 7,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "a0bbecca-0129-4649-9261-ef0fe69281aa"
              }
            }
          }
        }
      },
      "navigation" : [
        {
          "nav" : {
            "label" : "Customer Experience Analytics",
            "icon" : "/app/images/wxm.bcd45cc3.svg",
            "iconType" : "other",
            "navigateTo" : "wxm-metrics",
            "align" : "top"
          },
          "page" : {
            "id" : "wxm-metrics",
            "widgets" : {
              "comp1" : {
                "comp" : "agentx-wc-cloudcherry-widget",
                "attributes" : {
                  "metrics" : true
                },
                "properties" : {
                  "userModel" : "$STORE.app.userModel",
                  "spaceId" : "",
                  "metricsId" : "",
                  "isDarkMode" : "$STORE.app.darkMode",
                  "agentId" : "$STORE.agent.agentId"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "comp1"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          },
          "visibility" : "WXM_METRICS"
        },
        {
          "nav" : {
            "label" : "Team Performance Details",
            "icon" : "team",
            "iconType" : "momentum",
            "navigateTo" : "tpw",
            "align" : "top"
          },
          "page" : {
            "id" : "tpw-sup",
            "useFlexLayout" : true,
            "widgets" : {
              "comp1" : {
                "comp" : "agentx-wc-team-performance-widget",
                "width" : 100,
                "height" : 100,
                "wrapper" : {
                  "title" : "$I18N.tpw.wrapperTitle",
                  "id" : "tpw-1",
                  "maximizeAreaName" : "app-maximize-area"
                },
                "properties" : {
                  "tpwConfigs" : "$STORE.agent.tpwConfigs"
                }
              }
            }
          }
        }
      ]
    }
  },
  "supervisorAgent" : {
    "version" : "0.0.10",
    "appTitle" : "Supervisor & Agent Desktop",
    "logo" : "",
    "stopNavigateOnAcceptTask" : false,
    "dragDropEnabled" : false,
    "notificationTimer" : 8,
    "maximumNotificationCount" : 3,
    "browserNotificationTimer" : 8,
    "wxmConfigured" : true,
    "desktopChatApp" : {
      "webexConfigured" : true
    },
    "area" : {
      "advancedHeader" : [
        {
          "comp" : "agentx-webex"
        },
        {
          "comp" : "agentx-outdial"
        },
        {
          "comp" : "agentx-notification"
        },
        {
          "comp" : "agentx-state-selector"
        }
      ],
      "panel" : {
        "comp" : "md-tabs",
        "attributes" : {
          "class" : "widget-tabs"
        },
        "children" : [
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT_TAB"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "IVR_TRANSCRIPT"
                }
              }
            ],
            "visibility" : "IVR_TRANSCRIPT"
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "span",
                "textContent" : "Customer Journey"
              }
            ]
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "customer-journey-widget",
                "script" : "https://journey-widget.webex.com",
                "attributes" : {
                  "base-url" : "https://api-jds.prod-useast1.ciscowxdap.com",
                  "logs-on" : "true",
                  "project-id" : "6516e547907a2248f30eaff4",
                  "template-id" : "journey-default-templateNoEvents",
                  "read-only-aliases" : "true",
                  "icon-data-path" : "https://wxcc-dem.glitch.me/icons.json",
                  "limit" : "50",
                  "time-frame" : "All",
                  "live-stream" : "true"
                },
                "properties" : {
                  "interactionData" : "$STORE.agentContact.taskSelected",
                  "bearerToken" : "$STORE.auth.accessToken",
                  "organizationId" : "$STORE.agentContact.taskSelected.orgId"
                },
                "wrapper" : {
                  "title" : "Customer Journey Widget",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            ]
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "CONTACT_HISTORY_TAB"
                }
              }
            ]
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "CONTACT_HISTORY"
                }
              }
            ]
          },
          {
            "comp" : "md-tab",
            "attributes" : {
              "slot" : "tab",
              "class" : "widget-pane-tab"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP_TAB"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          },
          {
            "comp" : "md-tab-panel",
            "attributes" : {
              "slot" : "panel",
              "class" : "widget-pane"
            },
            "children" : [
              {
                "comp" : "slot",
                "attributes" : {
                  "name" : "SCREEN_POP"
                }
              }
            ],
            "visibility" : "SCREEN_POP"
          }
        ]
      },
      "homepage" : {
        "nav" : {
          "label" : "$I18N.common.homePageLabel",
          "icon" : "home",
          "iconType" : "momentum",
          "navigateTo" : "home",
          "align" : "top"
        },
        "page" : {
          "id" : "landing",
          "useFlexLayout" : true,
          "pageHeader" : {
            "comp" : "div",
            "children" : [
              {
                "comp" : "page-title",
                "attributes" : {
                  "pageTitle" : "$STORE.page.getDefaultPageTitle"
                }
              }
            ],
            "attributes" : {
              "style" : "margin: 16px 0px 16px 16px"
            }
          },
          "pageSubHeader" : {
            "comp" : "div",
            "attributes" : {
              "style" : "display: flex; float:right"
            },
            "children" : [
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.queueName",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-queue-filter",
                    "properties" : {
                      "selectedQueueList" : "$STORE.agent.selectedQueueList",
                      "managedQueues" : "$STORE.agent.managedQueues",
                      "isLoading" : "$STORE.agent.isManagedQueueLoading",
                      "isError" : "$STORE.agent.isManagedQueuesError"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;width:260px;"
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.channelType",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-channel-filter",
                    "properties" : {
                      "selectedChannelList" : "$STORE.agent.selectedChannelList"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-left:16px;width:260px; "
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "md-label",
                    "textContent" : "$I18N.pageSubHeader.managedTeams",
                    "attributes" : {
                      "style" : "margin-bottom:8px;"
                    }
                  },
                  {
                    "comp" : "agentx-wc-team-filter",
                    "properties" : {
                      "selectedTeamList" : "$STORE.agent.selectedTeamList",
                      "managedTeams" : "$STORE.agent.managedTeams",
                      "isLoading" : "$STORE.agent.isManagedTeamLoading",
                      "isError" : "$STORE.agent.isManagedTeamsError"
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-left:16px;width:260px;"
                }
              },
              {
                "comp" : "div",
                "children" : [
                  {
                    "comp" : "agentx-more-actions-wrapper",
                    "properties" : {
                      "actionList" : [
                        {
                          "comp" : "agentx-wc-goto-analyzer"
                        }
                      ]
                    }
                  }
                ],
                "attributes" : {
                  "style" : "display:block;margin-top: 20px;"
                }
              }
            ]
          },
          "widgets" : {
            "comp1" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "c04c307c-71fd-41f4-828f-a196f94ce08a"
              }
            },
            "comp2" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "bc3f908d-11fa-4f86-be9b-7edfe76eaa59"
              }
            },
            "comp3" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "3e4555a5-be23-46e6-8450-8ebf3f1c35e1"
              }
            },
            "comp4" : {
              "comp" : "analyzer-widget",
              "width" : 3,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "2902a699-bf70-4568-afa1-6857db3e0dc4"
              }
            },
            "comp5" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "21716c3a-09a9-476a-bab1-5fbcff226ac6"
              }
            },
            "comp6" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "0136c56b-c40f-47a0-af1c-1a180db1fd64"
              }
            },
            "comp7" : {
              "comp" : "analyzer-widget",
              "width" : 4,
              "height" : 5,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "e5e19275-0465-4e8c-923d-c9c06002330f"
              }
            },
            "comp8" : {
              "comp" : "analyzer-widget",
              "width" : 6,
              "height" : 7,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "9d80a068-099c-48e3-b8a8-207eb38c47c5"
              }
            },
            "comp9" : {
              "comp" : "analyzer-widget",
              "width" : 6,
              "height" : 7,
              "attributes" : {
                "is-dark-mode" : "$STORE.app.darkMode",
                "filter" : "$STORE.agent.analyzerInteractionFilter",
                "access-token" : "$STORE.auth.accessToken",
                "user-id" : "$STORE.agent.agentId",
                "org-id" : "$STORE.agent.orgId",
                "dashboard-id" : "a4e99697-06d8-4575-b25d-82ef348e2410",
                "widget-id" : "a0bbecca-0129-4649-9261-ef0fe69281aa"
              }
            }
          }
        }
      },
      "navigation" : [
        {
          "nav" : {
            "label" : "Team Performance Details",
            "icon" : "team",
            "iconType" : "momentum",
            "navigateTo" : "tpw",
            "align" : "top"
          },
          "page" : {
            "id" : "tpw-sup-agent",
            "useFlexLayout" : true,
            "widgets" : {
              "comp1" : {
                "comp" : "agentx-wc-team-performance-widget",
                "width" : 12,
                "height" : 19,
                "wrapper" : {
                  "title" : "$I18N.tpw.wrapperTitle",
                  "id" : "tpw-1",
                  "maximizeAreaName" : "app-maximize-area"
                },
                "properties" : {
                  "tpwConfigs" : "$STORE.agent.tpwConfigs"
                }
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Customer Journey",
            "icon" : "launch",
            "iconType" : "momentum",
            "navigateTo" : "JDS",
            "align" : "top"
          },
          "page" : {
            "id" : "JDS",
            "widgets" : {
              "right" : {
                "comp" : "customer-journey-widget",
                "script" : "https://journey-widget.webex.com",
                "attributes" : {
                  "base-url" : "https://api-jds.prod-useast1.ciscowxdap.com",
                  "logs-on" : "true",
                  "project-id" : "6516e547907a2248f30eaff4",
                  "template-id" : "journey-default-templateNoEvents",
                  "read-only-aliases" : "true",
                  "icon-data-url" : "https://wxcc-dem.glitch.me/icons.json",
                  "limit" : "20",
                  "time-frame" : "All",
                  "show-alias-icon" : "true",
                  "live-stream" : "true",
                  "condensed-view" : "true",
                  "enable-user-search" : "true"
                },
                "properties" : {
                  "interactionData" : "$STORE.agentContact.taskSelected",
                  "bearerToken" : "$STORE.auth.accessToken",
                  "organizationId" : "$STORE.agent.orgId",
                  "dataCenter" : "$STORE.app.datacenter"
                },
                "wrapper" : {
                  "title" : "Customer Journey Widget",
                  "maximizeAreaName" : "app-maximize-area"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "right"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Reporting",
            "icon" : "https://cdn0.iconfinder.com/data/icons/internet/512/e52-512.png",
            "iconType" : "other",
            "navigateTo" : "tabs",
            "align" : "top"
          },
          "page" : {
            "id" : "test",
            "widgets" : {
              "left" : {
                "comp" : "md-tabs",
                "children" : [
                  {
                    "comp" : "md-tab",
                    "textContent" : "Center Overview",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://analyzer-v2.wxcc-us1.cisco.com/analyzer/view/dashboard?tId=2572a6d8-b3f7-43a5-9550-7223250c4f5d&rId=141424"
                        },
                        "wrapper" : {
                          "title" : "Center Overview",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Survey Scores",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://analyzer-v2.wxcc-us1.cisco.com/analyzer/view/dashboard?tId=2572a6d8-b3f7-43a5-9550-7223250c4f5d&rId=155567"
                        },
                        "wrapper" : {
                          "title" : "Survey Scores",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "CC Monitor",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://analyzer-v2.wxcc-us1.cisco.com/analyzer/view/dashboard?tId=2572a6d8-b3f7-43a5-9550-7223250c4f5d&rId=139750"
                        },
                        "wrapper" : {
                          "title" : "CC Monitor",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Abandoned Contacts",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://analyzer-v2.wxcc-us1.cisco.com/analyzer/view/dashboard?tId=2572a6d8-b3f7-43a5-9550-7223250c4f5d&rId=-1181"
                        },
                        "wrapper" : {
                          "title" : "Abandoned Contacts",
                          "maximizeAreaName" : "app-maximize-area"
                        }
                      }
                    ]
                  }
                ]
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "$I18N.qmw.recordings",
            "icon" : "waveform",
            "iconType" : "momentum",
            "navigateTo" : "recordings",
            "align" : "top"
          },
          "page" : {
            "id" : "qmw-sup",
            "useFlexLayout" : true,
            "widgets" : {
              "comp1" : {
                "comp" : "agentx-wc-quality-monitoring-widget",
                "width" : 12,
                "height" : 19,
                "wrapper" : {
                  "title" : "$I18N.qmw.recordings",
                  "id" : "qmw-1",
                  "maximizeAreaName" : "app-maximize-area"
                },
                "properties" : {
                  "isDarkMode" : "$STORE.app.darkMode",
                  "isLoggedIntoStation" : "$STORE.app.isStationLoginSuccess"
                }
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "Webex WFO",
            "icon" : "contact-group",
            "iconType" : "momentum",
            "navigateTo" : "WFO",
            "align" : "top"
          },
          "page" : {
            "id" : "iframe",
            "widgets" : {
              "left" : {
                "comp" : "agentx-wc-iframe",
                "attributes" : {
                  "src" : "https://cc-tsa-codex.web.app/v1-12/demo/calabrio.htm"
                }
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "NovelVox",
            "icon" : "https://nds.novelvox.net/images/statistics.svg",
            "iconType" : "other",
            "navigateTo" : "NovelVox",
            "align" : "top"
          },
          "page" : {
            "id" : "novel-vox",
            "widgets" : {
              "main" : {
                "comp" : "md-tabs",
                "children" : [
                  {
                    "comp" : "md-tab",
                    "textContent" : "Sales Performance",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "d01-widget",
                        "properties" : {
                          "agentDnNumber" : "$STORE.agent.dnNumber",
                          "subStatus" : "$STORE.agent.subStatus",
                          "teamId" : "$STORE.agent.teamId",
                          "agentId" : "$STORE.agent.agentId",
                          "teamName" : "$STORE.agent.teamName",
                          "agentName" : "$STORE.agent.agentName",
                          "currentInteraction" : "$STORE.agentContact.taskSelected",
                          "taskMap" : "$STORE.agentContact.taskMap"
                        },
                        "script" : "https://nds.novelvox.net/webex?module=D01"
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Service Level",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "d03-widget",
                        "properties" : {
                          "agentDnNumber" : "$STORE.agent.dnNumber",
                          "subStatus" : "$STORE.agent.subStatus",
                          "teamId" : "$STORE.agent.teamId",
                          "agentId" : "$STORE.agent.agentId",
                          "teamName" : "$STORE.agent.teamName",
                          "agentName" : "$STORE.agent.agentName",
                          "currentInteraction" : "$STORE.agentContact.taskSelected",
                          "taskMap" : "$STORE.agentContact.taskMap"
                        },
                        "script" : "https://nds.novelvox.net/webex?module=D03"
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Team Monitor",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "d04-widget",
                        "properties" : {
                          "agentDnNumber" : "$STORE.agent.dnNumber",
                          "subStatus" : "$STORE.agent.subStatus",
                          "teamId" : "$STORE.agent.teamId",
                          "agentId" : "$STORE.agent.agentId",
                          "teamName" : "$STORE.agent.teamName",
                          "agentName" : "$STORE.agent.agentName",
                          "currentInteraction" : "$STORE.agentContact.taskSelected",
                          "taskMap" : "$STORE.agentContact.taskMap"
                        },
                        "script" : "https://nds.novelvox.net/webex?module=D04"
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Campaign Summary",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "d06-widget",
                        "properties" : {
                          "agentDnNumber" : "$STORE.agent.dnNumber",
                          "subStatus" : "$STORE.agent.subStatus",
                          "teamId" : "$STORE.agent.teamId",
                          "agentId" : "$STORE.agent.agentId",
                          "teamName" : "$STORE.agent.teamName",
                          "agentName" : "$STORE.agent.agentName",
                          "currentInteraction" : "$STORE.agentContact.taskSelected",
                          "taskMap" : "$STORE.agentContact.taskMap"
                        },
                        "script" : "https://nds.novelvox.net/webex?module=D06"
                      }
                    ]
                  }
                ]
              }
            },
            "layout" : {
              "areas" : [
                [
                  "main"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
          "nav" : {
            "label" : "2Ring",
            "icon" : "video-layout-prominent",
            "iconType" : "momentum",
            "navigateTo" : "2Ring",
            "align" : "top"
          },
          "page" : {
            "id" : "test2",
            "widgets" : {
              "left" : {
                "comp" : "md-tabs",
                "children" : [
                  {
                    "comp" : "md-tab",
                    "textContent" : "Wallboard",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/9pu9ag/fullscreen/toolbar"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Top Performer",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/0y3969/fullscreen/toolbar"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "ServiceNow",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/k2hm39/fullscreen/toolbar"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Floor Map",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/wx1iou/fullscreen/toolbar"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Dark Theme",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/w781wm/fullscreen/toolbar"
                        }
                      }
                    ]
                  },
                  {
                    "comp" : "md-tab",
                    "textContent" : "Power BI",
                    "attributes" : {
                      "slot" : "tab"
                    }
                  },
                  {
                    "comp" : "md-tab-panel",
                    "attributes" : {
                      "slot" : "panel"
                    },
                    "children" : [
                      {
                        "comp" : "agentx-wc-iframe",
                        "attributes" : {
                          "src" : "https://demo.2ring.cloud/viewer/#/anonymous/firc52/fullscreen/toolbar"
                        }
                      }
                    ]
                  }
                ]
              }
            },
            "layout" : {
              "areas" : [
                [
                  "left"
                ]
              ],
              "size" : {
                "cols" : [
                  1
                ],
                "rows" : [
                  1
                ]
              }
            }
          }
        },
        {
  "nav": {
    "label": "Tarek Supervisor Services",
    "icon": "https://cdn-icons-png.flaticon.com/512/3126/3126647.png",
    "iconType": "other",
    "navigateTo": "tarek-supervisor-services",
    "align": "top"
  },
  "page": {
    "id": "tarek-supervisor-services",
    "widgets": {
      "right": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://tareksupervisorservices.onrender.com"
        },
        "wrapper": {
          "title": "Tarek Supervisor Services",
          "maximizeAreaName": "app-maximize-area"
        }
      }
    },
    "layout": {
      "areas": [["right"]],
      "size": { "cols": [1], "rows": [1] }
    }
  }
},
{
  "nav": {
    "label": "Cisco WFM",
    "icon": "https://static.vecteezy.com/system/resources/previews/029/203/535/non_2x/management-icon-teamwork-management-icon-business-team-company-leader-supervisor-partnership-icon-organization-workforce-facility-crowd-management-businessman-career-development-crm-vector.jpg",
    "iconType": "other",
    "navigateTo": "WFM",
    "align": "top"
  },
  "page": {
    "id": "iframe",
    "widgets": {
      "left": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://login.calabriocloud.com/?realm=/bravo#/"
        }
      }
    },
    "layout": {
      "areas": [
        [
          "left"
        ]
      ],
      "size": {
        "cols": [
          1
        ],
        "rows": [
          1
        ]
      }
    }
  }
}
,
{
  "nav": {
    "label": "Control Hub Reskilling",
    "icon": "https://w7.pngwing.com/pngs/404/252/png-transparent-computer-icons-installation-computer-configuration-engineer-miscellaneous-logo-engineer-thumbnail.png",
    "iconType": "other",
    "navigateTo": "Control Hub Reskilling",
    "align": "top"
  },
  "page": {
    "id": "Control Hub Reskilling",
    "widgets": {
      "right": {
        "comp": "agentx-wc-iframe",
        "attributes": {
          "src": "https://admin.webex.com/wxcc/user-mgmt/skill-profiles"
        },
        "wrapper": {
          "title": "Control Hub Reskilling",
          "maximizeAreaName": "app-maximize-area"
        }
      }
    },
    "layout": {
      "areas": [
        [
          "right"
        ]
      ],
      "size": {
        "cols": [
          1
        ],
        "rows": [
          1
        ]
      }
    }
  }
}
      ]
    }
  }
}


## 3. Notes

- This layout is known to be valid and deployed on the 17 November 2025
    
- Use this as the first place to check when unsure about structure
    

``Then, in **`Spec – Example Layouts & Use Cases.md`**, you can just reference it:  ```markdown See [[Spec – Reference Layout – Agent & Supervisor]] for the full, production-grade JSON layouts.``