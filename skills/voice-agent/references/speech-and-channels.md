# Speech strategy and voice channels

## Speech strategy example

```json
{
  "agent_id": "<agent id>",
  "tts": {
    "pt-br": [
      { "provider": "<provider>", "config": { "voice_id": "<voice id>", "model_id": "<tts model>" } },
      { "provider": "<second provider>", "config": { "voice_id": "<voice id>", "model_id": "<tts model>" } }
    ],
    "*": [
      { "provider": "<provider>", "config": { "voice_id": "<voice id>", "model_id": "<tts model>" } }
    ]
  }
}
```

- For `config`, copy a working block from `defaults` in `moveo_list_speech_models` and change only what the user asked for.
- The tools do not create the account's own provider keys (`speech_models`). They only select one with `speech_model_id`.
- Use a second step from a different provider, so a provider outage does not stop calls.

## Voice integration types

| Type | Required `config` | Notes |
|---|---|---|
| `web_voice` | `stt_provider`, `tts_provider` and their provider blocks | The config can come later with `moveo_update_integration`. Take ready blocks from `moveo_list_voice_presets` and voices from `moveo_list_voice_providers`. |
| `twilio_voice` | `account_sid`, `auth_token` | `phone_number` is optional. |
| `telnyx_voice` | `api_key` | `phone_number` is optional. |

For `twilio_voice` and `telnyx_voice`:

- Moveo.AI creates the provider resources. Do not send the ids that the setup creates, such as `application_sid`.
- Without a `phone_number`, the integration serves SIP calls. The schema description says where to point the SIP side.
- A setup that the 60-second limit cuts short can leave resources in the provider account. Tell the user to check there.

To check, turn off or delete a channel, see the channel rules in the `get-started` skill.
