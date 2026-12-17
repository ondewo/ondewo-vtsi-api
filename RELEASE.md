# Release History

*****************

## Release ONDEWO VTSI API 9.8.0

### New Features

* [[OND235-255]](https://ondewo.atlassian.net/browse/OND235-255) Silero voice activity detection options per call:
  the vendored `ondewo/s2t` is `ondewo-s2t-api` 7.8.0 (was 7.6.0), whose
  `TranscribeRequestConfig.voice_activity_detection` oneof has a second arm, `Silero silero = 13` (`threshold`,
  `min_speech_duration_ms`, `min_silence_duration_ms`, `speech_pad_ms`; a set field overrides the pipeline value, an
  unset one keeps it). `S2tVtsiConfig.s2t_transcribe_request_config` therefore carries silero options to a pipeline
  whose voice activity detection is Silero (e.g. the native nemotron streaming pipelines).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The vendored `ondewo/s2t` also brings the other
  additions of `ondewo-s2t-api` 7.7.0 and 7.8.0: turn decisions (`return_turn_decisions`), the per-request
  `acoustic_model_lookahead`, language detection (`detected_language`), native nemotron streaming
  (`NemotronStreaming`) and processing metrics (`return_processing_metrics`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The vendored `ondewo/nlu` is `ondewo-nlu-api` 7.8.0
  (was 7.6.0): `SessionStep.interruption` (`SessionStepInterruption`), the `HeardTextPrecision` values
  `HEARD_TEXT_PRECISION_SENTENCE_ALIGNED` and `HEARD_TEXT_PRECISION_WORD_TIMED`, and
  `CreateAgentRequest.skip_system_entities`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The vendored `ondewo/t2s` is `ondewo-t2s-api` 6.8.0
  (was 6.7.0): `StreamingSynthesizeResponse` reports which part of the request text its audio speaks
  (`text_start_char`, `text_end_char`) and its `word_timings` (`WordTiming`).
* [[OND235-255]](https://ondewo.atlassian.net/browse/OND235-255) Documented: `TurnDetectionConfig.min_endpointing_delay_seconds`
  also goes into a supplied `silero` block (`min_silence_duration_ms`, 1000 x the delay); the dictation
  `s2t_slot_min_duration_off_seconds` is sent as `silero.min_silence_duration_ms` on a Silero pipeline, restored from
  `s2t_slot_min_duration_off_restore_seconds`, the configuration's or the pipeline's own value.

### Backwards Compatibility

No field of `ondewo/vtsi` changes, and the vendored protos only gain fields, messages, enum values and one oneof
member. A consumer that also installs `ondewo-nlu-client`, `ondewo-s2t-client` or `ondewo-t2s-client` must move them to
7.8.0, 7.8.0 and 6.8.0 together with this API, because both sides carry the same `ondewo/{nlu,s2t,t2s}` modules.

*****************

## Release ONDEWO VTSI API 9.7.0

### New Features

* [[OND233-463]](https://ondewo.atlassian.net/browse/OND233-463) A campaign can carry conversation outcome
  configurations: `Campaign.outcome_configurations = 24`, a list of `CampaignOutcomeConfiguration` (a unique
  `display_name`, a `CampaignOutcomeAggregation` and exactly one `rule`: `specific_intents`, `regex_user_input`,
  `regex_bot_answer`, `matched_parameter_value` or `llm_analysis`). The server stores and returns the list and never
  evaluates it; a client (AIM) calculates each call's values from its NLU conversation.
* Settable on `CreateCampaign` and `CampaignAssignment.new_campaign`, copied by `CloneCampaign`, updatable with the
  `update_mask` path `outcome_configurations` (replaces the whole list; a path below it is rejected).
  `ListCampaigns` returns it only when its `field_mask` names it; `StreamCampaignStatusResponse.campaigns` and the
  `campaign` of the `Add*ToCampaign` responses leave it empty.
* New messages `CampaignOutcomeConfiguration`, `CampaignOutcomeIntents`, `CampaignOutcomeIntent`,
  `CampaignOutcomeRegex`, `CampaignOutcomeParameterValue` and `CampaignOutcomeLlmAnalysis`, and the enum
  `CampaignOutcomeAggregation`. Additive: no existing field changes, and no new field is `optional`.

*****************

## Release ONDEWO VTSI API 9.6.1

### Bug Fixes

* Vendored protos byte-identical to the released service clients again: the vendored `ondewo/{nlu,qa,s2t,t2s,sip}`
  copies are the verbatim `ondewo-nlu-api` 7.6.0, `ondewo-s2t-api` 7.6.0, `ondewo-t2s-api` 6.7.0 and
  `ondewo-sip-api` 5.7.0 protos once more. 9.6.0 re-wrapped their descriptions (comments only, the descriptor set
  is unchanged), which changed the docstrings of every client's vendored `*_pb2.pyi` / `*_pb2_grpc.py`, so the
  Python client 9.6.0 no longer installs byte-identically over `ondewo-nlu-client`, `ondewo-s2t-client`,
  `ondewo-t2s-client` and `ondewo-sip-client`. `make doc_rendering_fix` / `doc_rendering_check` cover
  `ondewo/vtsi` only now, and `make release` runs the new `vendored_protos_check`, which fails unless every vendored
  tree is byte-identical to its API submodule.
* `ondewo/vtsi` is unchanged; only the Python client is released as 9.6.1.

*****************

## Release ONDEWO VTSI API 9.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every speech-to-speech and SIP setting that changes how a call behaves is
  settable per call through `CommonServicesConfig`. Every new scalar is `optional`: unset emits nothing (the
  deployment's `ONDEWO_VTSI_*` setting where one exists, else the service default); a set value WINS over the
  deployment's setting. A value outside its documented range is refused with `INVALID_ARGUMENT`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `InterruptionHandlingConfig`: `cancel_on_speech_while_thinking = 10`,
  `ai_teams_cancel_pending_on_interrupt = 11` (forwarded to the NLU as request metadata; unset keeps the NLU's
  deployment switch), `t2s_cancel_on_barge_in = 12`, `nlu_turn_control_enabled = 13`, `heard_report_enabled = 14`
  and `heard_text_alignment_enabled = 15`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `TurnDetectionConfig`: `s2t_emit_ms = 16` (20 - 1000), `s2t_request_partials = 17`,
  `s2t_request_end_of_speech_candidate = 18`, `smart_turn_threshold = 19` (0 - 1) and
  `post_unmute_phantom_window_seconds = 20` (0 - 1).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `ResponseTimingConfig`: `streaming_enabled = 6`, `nlu_call_stream_enabled = 7`,
  `turn_timeout_intent = 8` (the intent the turn timeout triggers) and `t2s_max_edge_silence_ms = 9` (-1 - 1000;
  `int32`, so that -1 can switch the trimming off).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `NluVtsiConfig`: `ai_teams_fillers_audible = 11`, `failure_apology_message = 12` (an
  empty text switches the apology off) and `session_id_from_sip_context = 13`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `S2tVtsiConfig.failure_sip_trigger = 3` (`hangup`, `human_handover` or `none`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `DtmfConfig`: `speech_guard_ms = 5` (0 - 5000) and `text_template = 6` (exactly one
  `{digits}`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New message `BotTransferConfig` (`VoiceInteractionConfig.bot_transfer_config = 7`), the
  transfers the bot starts itself: `outcome_timeout_ms` (0 - 10000), `failed_action` (`continue`, `hangup` or
  `exit`) and `warm_transfer_outcome_commit_timeout_seconds` (above 0 - 60).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New message `SipVtsiConfig` (`CommonServicesConfig.sip_vtsi_config = 6`), the media and
  SIP behaviour of the call's SIP container: `playback_latency_ms` (40 - 1000), `software_clock_enabled`,
  `rtp_stats_sample_interval_seconds` (0 or 1 - 3600), `hangup_wait_for_playback_timeout_seconds` (0 - 60),
  `outgoing_dial_watchdog_seconds` (above 30 - 600), `register_interval_seconds` (60 - 86400),
  `call_audio_stream_max_concurrent` (1 - 2) and `call_audio_stream_max_duration_seconds` (1 - 86400).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.dialed_number = 30` (output only, SHALLOW and FULL
  views): the inbound number a carrier-trunk caller dialled, from `X-ondewo-dialed-number` (digits with an optional
  `+`); empty for a call that did not come in over the trunk. Before, only the bot's SIP context carried it.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `NluVtsiConfig.ai_teams_push_max_age_seconds = 14` (0 - 3600, default 30;
  0 = off) and `ai_teams_push_max_spoken = 15` (0 - 16, default 2; 0 = off): a held AI Teams push older than the
  age is dropped (`stale`), and of the rest only the newest N are spoken (the others are dropped, `coalesced`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `T2sVtsiConfig.synthesize_timeout_seconds = 4` (1 - 120, default 20) and
  `cache_retention = 5` (`call`, the default, or `process`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `ResponseTimingConfig.nlu_call_stream_turn_timeout_seconds = 10` (5 - 600,
  default 120) and `nlu_call_stream_turn_quiet_seconds = 11` (1 - 60, default 5), the two waits of a turn on the
  call-length NLU request.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `CommonServicesConfig.max_call_duration_seconds = 7` (1 - 86400): a per-call
  cap counted from the connect, for callers and each inbound call of a listener; the deployment's caller cap still
  applies, the first one reached ends the call.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Documented: a worded final transcription too short to interrupt the bot is
  answered as the caller's next turn once the bot finished speaking, and an answer resumed after a FALSE
  interruption continues where its fade-out ended, so nothing is heard twice.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Documented the new dictation defaults of ondewo-csi: the hold is on by
  default but only for a turn whose NLU answer asks for a value (`DictationConfig.hold_enabled` unset; `true` adds
  the generic rule, `false` switches the hold off), and `expected_input_enabled` defaults to `true`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) 39 new `optional` fields are declared in the presence guard.

*****************

## Release ONDEWO VTSI API 9.5.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Warm intro of a WARM transfer: after the human target answered and before it is
  joined, an ONDEWO bot confirms a person is on the line, briefs them, asks whether they accept and, on a decline,
  what to tell the caller; the caller waits with the paused bot. Configured by the new `WarmTransferConfig`
  (`call_configs.proto`, 22 `optional` scalars plus `intro_text_source`, `on_intro_unavailable` and
  `intro_listener_names`) on four levels, the most specific winning per field:
  `TransferCallRequest.warm_transfer_config = 9`, `VoiceInteractionConfig.warm_transfer_config = 6`,
  `VtsiProject.warm_transfer_defaults = 22` and the deployment. Off unless `enabled` is set and the deployment
  switch `ONDEWO_VTSI_WARM_TRANSFER_ENABLED` is on; an explicit `enabled=true` otherwise is `FAILED_PRECONDITION`
  `reason=warm-intro-disabled`. New top-level enums `WarmIntroTextSource`, `WarmIntroUnavailablePolicy`,
  `WarmIntroDecision` and `WarmIntroDecidedBy`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A WARM transfer with a warm intro answers `TRANSFER_OUTCOME_PENDING`; its final
  outcome arrives in `Call.last_transfer` and the events. New `TransferOutcome` values `TRANSFER_OUTCOME_DECLINED = 9`,
  `TRANSFER_OUTCOME_NO_DECISION = 10`, `TRANSFER_OUTCOME_TARGET_UNAVAILABLE = 11` and
  `TRANSFER_OUTCOME_INTRO_UNAVAILABLE = 12`; `CallTransferRecord` gains `warm_intro = 7` (`WarmIntroRecord`, no text)
  and `effective_warm_transfer_config = 8` (the resolved configuration).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Events `VTSI_EVENT_CALL_WARM_INTRO_STARTED = 124`, `_ACCEPTED = 125`,
  `_DECLINED = 126`, `_NO_DECISION = 127`, `_TARGET_UNAVAILABLE = 128` and the WARNING
  `VTSI_EVENT_CALL_WARM_TRANSFER_OUTCOME_NOTICE_UNDELIVERED = 129`; `VTSI_EVENT_CALL_TRANSFERRED` carries
  `intro_skipped_reason` when an enabled intro was skipped. No event carries a text or a full phone number.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `VtsiProject.feature_availability = 23` (output only,
  `VtsiProjectFeatureAvailability`: `warm_intro` as `WarmIntroAvailability`, `warm_intro_phase_b`, `ivr` as
  `IvrAvailability`), `VtsiProject.ivr_menus_enabled = 24` (`optional bool`, unset = `true`) and
  `VtsiProject.transfer_target_directory = 25` (`map<string, TransferTargetDirectoryItem>`, at most 200 targets:
  display name and description of a human transfer target).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `SoftphoneAccount.description = 22`: the person or role behind the account, used
  by a warm intro's briefing; updatable with the mask path `description`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) New service `IvrMenus` (`ivr_menus.proto`): keypad (DTMF) menus on a project's
  inbound phone numbers, run by the project's Asterisk as generated dialplan. 12 RPCs: `CreateIvrMenu`,
  `GetIvrMenu`, `UpdateIvrMenu`, `DeleteIvrMenu`, `ListIvrMenus`, `ValidateIvrMenu`, `PublishIvrMenu`,
  `CloneIvrMenu`, `ListIvrMenuRevisions`, `TestIvrMenu` (asynchronous: returns an `IvrMenuTest` at once, run
  inside the Asterisk, never dials a person), `GetIvrMenuTest` and `GetIvrMenuDialplan`. Node types MENU, PLAY,
  ROUTE, HANGUP, SCHEDULE and GOTO_MENU (into another published menu of the project); per-node traffic counters in
  `IvrMenu.node_stats` (field mask path `node_stats`). Off unless the deployment sets `ONDEWO_VTSI_IVR_ACTIVE=true`
  (otherwise `UNIMPLEMENTED reason=ivr-disabled`). `ListIvrMenusRequest.page_token` and
  `ListIvrMenuRevisionsRequest.page_token` are `optional`, as in Campaigns.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `CallTarget.ivr_menu_name = 5`: `TransferCall(TRANSFER_MODE_BLIND)` into a published
  IVR menu. `Call.ivr_menu_display_name = 27` and `Call.ivr_path = 28` (output only) record the menu and the option
  labels a caller took before the bot answered.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.ivr_menu_name = 29` (output only): the resource name
  (`projects/<project_uuid>/ivr_menus/<ivr_menu_uuid>`) of the IVR menu `Call.ivr_menu_display_name` names, so a client
  finds the menu by id instead of by its label; empty when the call did not pass an IVR menu.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Events `VTSI_EVENT_IVR_MENU_CREATED = 1001`, `_UPDATED = 1002`, `_DELETED = 1003`,
  `_PUBLISHED = 1004`, `_PUBLISH_FAILED = 1005` and `_TESTED = 1006`; they carry counts, never a phone number.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `docs/warm_transfer.md`: a hand-written guide to warm intros (levels, defaults,
  preconditions, outcomes, events, security and privacy).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `docs/ivr_menus.md`: a hand-written guide to IVR menus (the graph, prompts,
  lifecycle, test calls, the headers a bot receives, every validation issue code, configuration and privacy).
* Tracking ondewo-nlu-api 7.6.0 (`tags/7.6.0`; was 7.4.0) and ondewo-sip-api 5.7.0 (`tags/5.7.0`; was 5.6.0). The
  vendored `ondewo/nlu`, `ondewo/qa` and `ondewo/sip` trees are byte-identical copies at those tags. The nlu tree brings the 7.5.0
  surface with it (the `Logs` service, turn control on `StreamingDetectIntent`) and 7.6.0's
  `PrepareWarmTransferIntro` / `GetWarmTransferIntroOutcome` and `Agent.warm_transfer_settings`; the sip tree brings
  transfer delegation, `SipStatus.capabilities` and the warm-transfer outcome notice. A consumer that also installs
  `ondewo-nlu-client` or `ondewo-sip-client` must move them together with this API.
* Tracking ondewo-t2s-api 6.7.0 (`tags/6.7.0`; was 6.6.0). The vendored `ondewo/t2s` tree is a byte-identical copy
  at that tag; 6.7.0 changes only comments in `text-to-speech.proto`, no message, field or RPC.
* Tracking ondewo-s2t-api 7.6.0 (`tags/7.6.0`; was `c96712335d732c054c33b23eb6c7dbd533e1b253`). The vendored
  `ondewo/s2t` tree is a byte-identical copy at that tag: `TurnDetectionOptions` chooses its turn detector with `oneof oneof_turn_detector`
  (`turn_detection_chat_llm_options`, `turn_detection_end_of_utterance_llm_options`,
  `turn_detection_ondewo_de_options`, `turn_detection_ondewo_de_fusion_options`,
  `turn_detection_pipecat_smart_turn_options`), fields 3 - 5 are deprecated but still honoured, and the 7.6.0
  pre-release field numbers 6 - 16 are reused; `turn_detection_ondewo_de_options` and
  `turn_detection_pipecat_smart_turn_options` also carry `end_of_turn_probability_threshold`. A consumer that also installs `ondewo-s2t-client` must move it
  together with this API. This API's own `TurnDetectionConfig` is unchanged.

### Breaking Changes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The clients of this release are generated with
  ondewo-proto-compiler 5.17.0 (protoc 35.1; was 5.15.7), pinned by `ONDEWO_PROTO_COMPILER_VERSION`. The generated
  code requires these runtimes or newer:
  * Python: `protobuf>=7.35.1` and `grpcio>=1.85.1` (every `_pb2.py` carries `# Protobuf Python Version: 7.35.1`,
    every `_pb2_grpc.py` `GRPC_GENERATED_VERSION = '1.85.1'`, and both refuse an older runtime at import), so
    `requires-python >=3.10`. The `.pyi` stubs come from mypy-protobuf 5.1.0. The Python client no longer
    declares `grpcio-tools`, `grpcio-reflection` or `mypy-protobuf` as runtime dependencies.
  * Java: protobuf-java 4.35.1, grpc-java 1.85.1, proto-google-common-protos 2.82.0.
  * C#: Google.Protobuf 3.35.1, Grpc.Core.Api / Grpc.Net.Client 2.85.0, Google.Api.CommonProtos 2.17.0.
  * PHP: `google/protobuf` 5.35.1 (a major step from 4.33.6; needs php >= 8.2.0) and `grpc/grpc` 1.85.0.
  * Go: `google.golang.org/grpc` v1.85.0, `google.golang.org/protobuf` v1.36.12, `go 1.26.0`.
  * Rust: prost / prost-types 0.14.6, tonic / tonic-prost 0.14.9.
  * js, typescript: grpc-web 2.1.1 (`protoc-gen-grpc-web` 2.1.1), `google-protobuf ^4.0.3`. grpc-web 2.1.1 limits
    a response to 4 MB by default; a client that receives more must set `maxReceiveMessageSize`.
  * Angular: `"grpc-web": "2.1.1"` as an exact direct dependency plus `"overrides": { "grpc-web": "$grpc-web" }`
    (`@ngx-grpc/grpc-web-client` still declares the peer `grpc-web ^1.2.1`), `@ngx-grpc/*` `~3.1.2`,
    `google-protobuf ~3.21.4`.
  * Nodejs: `@grpc/grpc-js` 1.14.7 and `google-protobuf` 3.21.4.
  * C++: unchanged (protobuf 3.21.12, grpc 1.51.1).

*****************

## Release ONDEWO VTSI API 9.4.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Calls.SendCallDtmf` presses DTMF keys on a
  connected call (`digits`: 1 to 64 of `0-9 * # A-D`), sent as RFC 4733 events one every 250 ms, never interleaved
  with an earlier request; event `VTSI_EVENT_CALL_DTMF_SENT = 123` carries the NUMBER of keys only. Authorized and
  audited like `SetCallMediaControl`. Built on ondewo-sip-api 5.6.0 (`SipSendDtmf`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `VoiceInteractionConfig.dtmf_config = 5`
  (`DtmfConfig`) configures the keys a caller presses per call: `enabled`, `barge_in`, `inter_digit_timeout_ms`
  (300 - 10000) and `undeclared_policy` (`DROP` / `COMMIT_SINGLE`), all `optional`; unset keeps the deployment's
  value.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `docs/dtmf.md`: a hand-written guide to DTMF
  on the VTSI API: `Calls.SendCallDtmf` (semantics, authorization, every error), `VTSI_EVENT_CALL_DTMF_SENT`, the
  per-call `DtmfConfig` and its replica settings, security, Python examples and limits.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `InterruptionHandlingConfig` gains
  `optional int32 interruption_fade_out_ms = 9`: the duration in milliseconds over which the bot's voice fades out
  (raised cosine) when the caller interrupts it, instead of stopping abruptly. Default 100, valid range 0 - 500,
  `0` = stop at once; a value outside the range is refused with `INVALID_ARGUMENT`. Unset keeps the deployment's
  default. Wire-compatible with 9.3.0: a 9.3.0 client simply never sends the field.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `TurnDetectionConfig` configures the turn
  detection decision, its context and dictation per call: `conversation_context_turns`, `semantic_model_name`,
  `end_of_turn_probability_threshold`, `hold_bands`, `uncertain_min_words`, `incomplete_max_silence_seconds`,
  `exact_probability` (semantic mode only), `final_merge_window_seconds`, and a `DictationConfig` sub-message that
  maps 1:1 to ondewo-csi's `CSI_DICTATION_*` settings (a per-call category map; `generic` is not a category and is
  refused). Ranges and `INVALID_ARGUMENT` rules are documented per field; the model endpoint is deliberately not
  configurable per call. Every field is `optional`; unset keeps the deployment's behaviour.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Preemptive (speculative) generation of the answer
  is configurable per call, in the config of the service each setting belongs to:
  * `NluVtsiConfig.preemptive_generation_config = 10` (`NluPreemptiveGenerationConfig`): `max_drafts_per_turn`
    (default 2, range 0 - 5), `min_stable_dwell_seconds` (default 0.25, range 0 - 2) and `min_interval_seconds`
    (default 0.5, range 0 - 5).
  * `T2sVtsiConfig.preemptive_synthesis_config = 3` (`T2sPreemptiveSynthesisConfig`): `enabled` (default true;
    `false` asks the NLU only and synthesizes at the commit) and `chunked` (default false; hands a matching draft
    over chunk by chunk while it is still being synthesized; it needs
    `ResponseTimingConfig.t2s_chunked_streaming_enabled`, is ignored without it and has no effect while `enabled`
    is false).
  * `CsiVtsiConfig.preemptive_generation_config = 7` (`CsiPreemptiveGenerationConfig`): `enabled` (default: the
    deployment's setting) and `commit_wait_timeout_seconds` (default 3.0, range 0 - 3; the commit waits for the
    whole draft while `chunked` is off and only for the draft's first chunk while it is on).

  Every scalar is `optional`; unset keeps the deployment's value, and a value outside its range is refused with
  `INVALID_ARGUMENT`. `ResponseTimingConfig.preemptive_generation_enabled = 4` is **deprecated** in favour of
  `CsiPreemptiveGenerationConfig.enabled`: it is still honoured when set alone, a request that sets both to
  different values is refused with `INVALID_ARGUMENT`, and its documented default is corrected from `false` to the
  deployment's setting (true unless changed). Wire-compatible: a client without these fields simply never sends them.
* `ondewo-s2t-api` moves to 7.6.0 (the matching `TurnDetectionOptions` fields, the pipecat Smart Turn fields and
  the turn-detection model selection by model name, `UtteranceDetectionOptions.min_audio_chunk_size`,
  `UtteranceDetectionOptions.transcribe_not_final_period_seconds`, the per-request partial-transcription period, and
  `StreamingSpeechRecognition.transcribe_not_final` as `optional bool`, wire-compatible: unset means the S2T server
  default, now `true`, and an explicit `false` opts out). Until 7.6.0 is tagged the Makefile pins
  `ONDEWO_S2T_API_GIT_BRANCH` to the full commit SHA.
  `ondewo-nlu-api` 7.4.0, `ondewo-t2s-api` 6.6.0 and `ondewo-sip-api` 5.5.2 are unchanged.

*****************

## Release ONDEWO VTSI API 9.3.0

### Improvements

* **No `ondewo.vtsi` proto change since 9.2.0**; a 9.2.0 client and a 9.3.0 client speak the same vtsi wire.
* Tracking [ondewo-nlu-api 7.4.0](https://github.com/ondewo/ondewo-nlu-api/releases/tag/7.4.0) (was 7.1.0). The
  vendored `ondewo/nlu` tree changes exactly as nlu-api did:
  * `session.proto` gains `LlmAgentNodeEvent` (streamed as `llm_agent_node_event` on `StreamingDetectIntent`)
    and the per-base-URL `LlmBaseUrlUsage` breakdown in `LlmTelemetryReport`.
  * `agent.proto` gains a base-URL filter on the agent and session statistics requests.
  * `operation_metadata.proto` gains the `REPARSE_DATASET` operation type.
  * `rag.proto` moves `max_pages` from `RagCrawlerDeepCrawlerConfig` to `RagCrawlerConfig` (nlu-api 7.3.0).
* `ondewo-s2t-api` 7.5.0, `ondewo-t2s-api` 6.6.0 and `ondewo-sip-api` 5.5.2 are unchanged.
* MINOR rather than patch because the vendored surface grew. The client SDKs vendor these nlu files, so a
  consumer that also installs `ondewo-nlu-client` must move both together: vtsi-client 9.3.x pairs with
  ondewo-nlu-client 7.4.x.

*****************

## Release ONDEWO VTSI API 9.2.0

### Improvements

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **No proto change since 9.1.0.** The `ondewo.vtsi` protos and every vendored
  `ondewo/nlu`, `ondewo/qa`, `ondewo/s2t`, `ondewo/t2s` and `ondewo/sip` file are byte-identical to 9.1.0; a
  9.1.0 client and a 9.2.0 client speak the same wire.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The `ondewo-sip-api` submodule is pinned to
  [5.5.2](https://github.com/ondewo/ondewo-sip-api/releases/tag/5.5.2) (was 5.5.0), the version the
  `ondewo-sip-client` packages are released at; its `ondewo/sip` protos are unchanged.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Release process: `make release_all_clients` runs every client's read-only `release_preflight` first
  and releases nothing if one fails; a client counts as already released (SKIP) only when its tag is on origin
  AND its `release_verify` passes; one devops-accounts clone per run, handed to each client as an absolute
  path and deleted on every exit path; the client clone and the client build run under `umask 022` so the
  clients' docker toolchains can read their own checkout.

### Client SDKs

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Python - breaking:** the singular `Calls` wrappers `delete_caller`, `stop_caller`, `stop_listener`
  and `delete_listener` now take the singular request and call the singular RPC (`DeleteCaller`, ...); they
  used to take the plural request and call the plural RPC. Code that passed a plural request must call the
  plural wrapper (`delete_callers`, `stop_callers`, `stop_listeners`, `delete_listeners`) instead. New wrappers
  `get_scheduled_caller`, `list_scheduled_callers` and `cancel_scheduled_caller`, so every `ondewo.vtsi` RPC has
  a sync and an async wrapper. That is why this release is 9.2.0 and not 9.1.1.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Every client (python, nodejs, typescript, angular, js, cpp, csharp, go, java, php, rust) implements the
  same release contract: a read-only `release_preflight` (credentials valid, version new on origin and on the
  registry, release notes present), the full test suite before anything is committed or published, publishing
  before anything is pushed where the registry allows it, and a `release_verify` that waits until the registry
  serves the version. API-surface tests derive the expected services and RPCs from these protos instead of
  hard-coded lists.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) CI of the clients runs on `ubuntu-24.04` with current action majors, on master, release branches and
  tags; the npm clients install with `npm ci`, the rust client builds with `--locked`.

*****************

## Release ONDEWO VTSI API 9.1.0

### Breaking changes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Source-breaking for clients: the message
  `CampaignDisplayName` is removed.** A campaign display name is now a plain `string` member of each
  campaign selector oneof, and the project it is resolved in is a separate top-level
  `string vtsi_project_name`. Every old field number is `reserved` and never reused with another type, so the
  change is wire-safe: an old client that still sends the removed message field is read by a 9.1.0 server as
  an unknown field (the selector is then empty and the request is refused with `INVALID_ARGUMENT`, also with
  authorization enforced), never as a wrong value. Code that builds a `CampaignDisplayName` no longer compiles and must move to the new fields:

  | Message | 9.0.0 | 9.1.0 |
  | --- | --- | --- |
  | `GetCampaignRequest`, `DeleteCampaignRequest`, `GetCampaignStatisticsRequest`, `StartCampaignRequest`, `StopCampaignRequest`, `HardStopCampaignRequest`, `ResumeCampaignRequest` | `CampaignDisplayName display_name = 2` | `string display_name = 3` + `string vtsi_project_name = 4`; `reserved 2` |
  | `ListCampaignCallsRequest` | `CampaignDisplayName campaign_display_name = 7` | `string display_name = 8` + `string vtsi_project_name = 9`; `reserved 7`, `reserved "campaign_display_name"` |
  | `CampaignAssignment` | `CampaignDisplayName campaign_display_name = 4` | `string display_name = 5`; `reserved 4`, `reserved "campaign_display_name"` |

  `vtsi_project_name` (`projects/<project_uuid>/project`) is REQUIRED with `display_name` (`INVALID_ARGUMENT`
  when empty or malformed) and, when sent with the resource name, must be the campaign's project. A malformed
  selector is `INVALID_ARGUMENT` for every authenticated caller, also with authorization enforced; a
  well-formed request naming a project the caller holds no role on (an unknown one included) is
  `PERMISSION_DENIED` there. A
  `CampaignAssignment` has no project field of its own: its project is the enclosing request's
  `AddCallersToCampaignRequest.vtsi_project_name` / `AddScheduledCallersToCampaignRequest.vtsi_project_name`.
  Where the old and the new member share the name `display_name` only the number can be reserved; JSON
  clients note that `displayName` changes from an object to a string there.

### Behaviour changes

Server behaviour of 9.1.0 that an existing 9.0.0 client can observe without sending any new field (old -> new):

#### Calls

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`SetCallMediaControl` with both settings
  `CALL_MEDIA_SETTING_UNCHANGED`:** `INVALID_ARGUMENT` -> a read of the current media control state
  (`changed = false`, no audit record, no event).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Batch entry `error_message`:** free text ->
  prefixed with the name of the gRPC status code the single RPC would have answered (e.g. `NOT_FOUND: ...`), in
  `StopCallers`, `StopListeners`, `DeleteCallers`, `DeleteListeners`, `StopCalls` and `TransferCalls`; the
  batch-level `error_message` is a summary.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Order of the `Stop*` / `Delete*` batch
  entries:** unspecified -> request order (`StopCallers`, `StopListeners`, `DeleteCallers`, `DeleteListeners`:
  one entry per distinct name; `StopCalls`: one entry per distinct requested name).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Page tokens of `ListCallers`,
  `ListListeners`, `ListScheduledCallers` and `ListCalls`:** a documented position format, accepted with any
  filter -> OPAQUE and bound to the `vtsi_project_name` and the filters / selectors / sorting of the listing; a
  token issued for another listing is `INVALID_ARGUMENT`. `page_size`, `call_view` and `field_mask` may still
  change between pages. The four responses now report `total_size`, the exact number of matches across all
  pages. The default `page_size` is unchanged (25; at most 1000; negative is `INVALID_ARGUMENT`), and a request
  with `page_size` `0` keeps the page size its `page_token` was issued with, so a 9.0.0 client that set its size
  in the position token keeps that page length on every page.

#### Events

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Concurrent changes of the same event
  subscription or webhook:** not detected -> the change that lost the race is refused with `ABORTED`,
  nothing written (retry).

#### Projects

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Unknown project:** `FAILED_PRECONDITION` ->
  `NOT_FOUND` (with authorization enforced, a caller without a role on the project, an unknown one included,
  receives `PERMISSION_DENIED`, so the answer does not reveal whether the project exists).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`CreateVtsiProject` naming a project that
  exists:** `FAILED_PRECONDITION` -> `ALREADY_EXISTS`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`DeployVtsiProject` on a `DEPLOYED`
  project:** `INVALID_ARGUMENT` -> idempotent success (nothing is restarted); a deploy arriving while another
  deploy of the project runs waits for it and then finds the project `DEPLOYED`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Project lifecycle lock timeout** (another
  create, update, deploy, undeploy or delete of the same project held it too long): `INTERNAL` -> `ABORTED`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **A failed `DeployVtsiProject`:** the project
  ends `UNDEPLOYED` -> it ends in the new status `DEPLOY_FAILED` (value `8`), with the reason in
  `VtsiProject.status_message`. `DEPLOY_FAILED` behaves like `UNDEPLOYED` (deploy again, update, delete);
  undeploying it makes it `UNDEPLOYED`. A client built against 9.0.0 sees value `8` as an unknown enum value.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Page tokens of `ListVtsiProjects`:**
  documented as OPAQUE (never construct or parse one). Keep every other request field unchanged while paging: a
  token sent with other filters or sorting is not guaranteed to be rejected. The default `page_size` is
  unchanged (25; at most 1000; negative is `INVALID_ARGUMENT`).

#### Logs

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Unknown project** on `StreamCallLogs`,
  `ListCallLogs`, `GetCallLogStream`, `ListCallLogStreams` and `DeleteCallLogs`: an empty result -> `NOT_FOUND`
  (with authorization enforced, a caller without a role on the project receives `PERMISSION_DENIED` first).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Inverted time window** (`start_time` after
  `end_time`) in a log filter: an empty page -> `INVALID_ARGUMENT`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`StreamCallLogs` ended because the role was
  revoked or the credential expired:** only an error status -> a final message carrying a `resume_token` (and
  `end_reason_code`), then the error status.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Page tokens of `ListCallLogStreams`:**
  documented as OPAQUE; keep every other request field unchanged while paging (a token sent with another
  filter is not guaranteed to be rejected). The default `page_size` is unchanged (25; at most 1000; negative is
  `INVALID_ARGUMENT`).

### New features

#### Across services

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Partial responses (`field_mask`) for
  campaigns and every listing.** A `google.protobuf.FieldMask field_mask` was added to `CreateCampaignRequest`
  (3), `GetCampaignRequest` (5), `UpdateCampaignRequest` (3), `DeleteCampaignRequest` (5, paths of
  `DeleteCampaignResponse`), `ListCampaignsRequest` (5), `ListCampaignCallsRequest` (10), `ListCallersRequest`
  (4), `ListListenersRequest` (4), `ListScheduledCallersRequest` (5), `ListCallsRequest` (5),
  `ListCallLogsRequest` (8), `ListCallLogStreamsRequest` (4), `ListVtsiEventSubscriptionsRequest` (4),
  `ListWebhooksRequest` (4) and `ListVtsiProjectsRequest` (5). The convention is the one of
  `GetSoftphoneAccountRequest.field_mask`: paths are relative to the returned resource (for a listing, to the
  element type), the identifying field (`name`; `log_stream` and `seq` for a `CallLogEntry`) is always
  populated, unset or empty returns every field, an unknown path is rejected with `INVALID_ARGUMENT` naming
  it, and nested paths through singular message fields are allowed. The mask is applied after any view and
  any redaction, so it can only narrow a response. `ListSoftphoneAccounts` and `ListSoftphoneCertificates`
  already had one.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Dry runs (`validate_only`).** `bool
  validate_only` was added to `StartCallerRequest` (5), `StartCallersRequest` (6), `StartListenerRequest` (5),
  `StartListenersRequest` (5), `UpdateCallerRequest` (4), `UpdateCallersRequest` (4), `UpdateListenerRequest` (4),
  `UpdateListenersRequest` (4), `CreateVtsiProjectRequest` (3), `UpdateVtsiProjectRequest` (4) and
  `DeleteCallLogsRequest` (3). It runs every check of the real request (validation, authorization, the live
  checks against the upstream services and the project limit; for a project update the merge over the stored
  project and the configuration render) but starts, deploys, writes, reserves and deletes nothing, emits no
  event and touches no Asterisk; it answers with the same error or with the would-be resource (server-assigned
  and output-only fields empty on a start or create; `DeleteCallLogs` reports what would be deleted). A dry run
  neither reads nor stores an `idempotency_key`. In an entry of a batch (`StartCallers`, `StartListeners`,
  `StartScheduledCaller(s)`, `AddCallersToCampaign`, `AddScheduledCallersToCampaign`, the `Update*s` batches) it
  must be unset, otherwise the whole request is `INVALID_ARGUMENT`.

#### Calls

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Partial responses (`field_mask`) for every
  CRUD RPC of callers, listeners and calls.** A `google.protobuf.FieldMask field_mask` was added to
  `StartCallerRequest` (4), `StartCallersRequest` (5), `StartListenerRequest` (4), `StartListenersRequest` (4),
  `GetCallerRequest` (4), `GetListenerRequest` (4), `GetCallRequest` (4), `StopCallerRequest` (2),
  `StopCallersRequest` (2), `StopListenerRequest` (2), `StopListenersRequest` (2), `DeleteCallerRequest` (2),
  `DeleteCallersRequest` (2), `DeleteListenerRequest` (2), `DeleteListenersRequest` (2), `StopCallRequest` (3),
  `StopCallsRequest` (3) and `StopAllCallsRequest` (2), and to the new `Update*` requests. Same convention as
  above. Where a response WRAPS the resource (`StartCallerResponse.caller`, `StartListenerResponse.listener`,
  `UpdateCallerResponse.caller`, ...), the paths are relative to the wrapped resource (`call_name`, not
  `caller.call_name`), the wrapped resource's `name` and every other field of the response are always populated,
  and a batch request's mask applies to the resource of every entry. Where a response carries no resource (the
  `Stop*` / `Delete*` responses), the paths are those of the response itself (in a batch: of each entry), i.e.
  `error_message` (and `vtsi_project_name` for `StopCallResponse`), with `name` / `call_name` always populated,
  following `DeleteCampaignRequest.field_mask`. A mask never changes what the RPC does, an unknown path is
  refused with `INVALID_ARGUMENT` before anything is started, stopped, deleted or written, and the mask is not
  part of the `idempotency_key` comparison. A `StartCallerRequest` / `StartListenerRequest` that is an ENTRY of
  another request (`StartCallers`, `StartListeners`, `StartScheduledCaller(s)`, `AddCallersToCampaign`,
  `AddScheduledCallersToCampaign`) must leave its own `field_mask` unset, otherwise the whole request is refused
  with `INVALID_ARGUMENT` naming the entry; the same holds for the entries of the `Update*s` batches.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Updating callers, listeners and calls
  (`update_mask`).** New RPCs `Calls.UpdateCaller`, `UpdateCallers`, `UpdateListener`, `UpdateListeners`,
  `UpdateCall` and `UpdateCalls`, with the messages `Update{Caller,Listener,Call}{Request,Response}` and
  `Update{Callers,Listeners,Calls}{Request,Response}`. Each single request carries the resource (identified by its
  `name`), a required `google.protobuf.FieldMask update_mask` (paths relative to the resource) and a
  `field_mask`. The `update_mask` rules are those of `UpdateCampaign`: an empty mask and an unknown, output-only
  or immutable path are `INVALID_ARGUMENT` naming the path; a named path with an unset value writes the create
  default; a message path replaces the message, a scalar / repeated / map path replaces that field, a `oneof`
  member path sets or clears that member, and a path below a repeated or map field is refused.
  * **Caller**: updatable `sip_caller_config` and `common_services_config` (and any nested sub-path).
    **Listener**: updatable `sip_base_config` and `common_services_config` (and any nested sub-path). `name` and
    `call_name` are output only. The update changes the STORED configuration only, and the result must be valid
    as a `StartCallerRequest` / `StartListenerRequest`. A running container and every call it takes are never
    changed: nothing is restarted, redeployed or reconfigured. The stored configuration takes effect only when
    the server RECREATES the resource from it, which it does when it recycles a project's listeners and pooled
    (persistent) callers onto the project's Asterisk: an `UpdateVtsiProject` of a deployed project, the recovery
    after the project's Asterisk restarted, a change of the project's TLS trust anchor. The listener / pooled
    caller started in its place runs the updated configuration. An in-place container restart (the server's
    restore of listener containers at start-up, the call monitor's health restart, `docker restart`) keeps the
    deployed configuration. A caller that is not pooled is one call and is never deployed again, so updating it
    changes only its stored and returned configuration and never any present or future call; an idle pooled
    caller is matched to later `StartCaller` requests by the configuration its container runs, never by an
    updated stored one. Updating a caller never changes a campaign (an attempt of a campaign call is configured
    by the campaign and the campaign call). A STOPPED caller is updated from an empty configuration, so the
    update must state a complete one; a STOPPED listener has no stored configuration and is `NOT_FOUND`.
  * **Credentials follow their endpoint.** An update that moves an upstream (the `host`, `port` or `grpc_cert` of
    the NLU, S2T or T2S base config, or the RabbitMQ `host` / ports) must also write every credential path of that
    upstream that holds a stored value (NLU `credentials`, `auth_token`, `http_basic_auth_token`, `contexts`; S2T
    `s2t_transcribe_request_config`; T2S `t2s_request_config`; RabbitMQ `user` and `password`), otherwise it is
    `INVALID_ARGUMENT` naming the paths to add. A stored credential, which the response redaction withholds from a
    `PROJECT_EXECUTOR`, is thereby never sent to an endpoint the request chose, also not by the live validation.
  * An update of a caller or listener waits, for a bounded time, while an update, deploy or undeploy of its
    project runs (so a recycle cannot start the replacement from the configuration it captured before the
    update and lose it), and answers `ABORTED`, writing nothing, when that time runs out.
  * **Call**: `Call` gained `map<string, string> labels = 26`, client-defined descriptive labels and its only
    mutable field: the only updatable path is `labels`, which replaces the whole map (at most 64 entries, keys
    `[a-z][a-z0-9_.-]{0,62}`, values of at most 256 characters, checked for their length only, so control characters are accepted and returned verbatim; exactly the bounds of `SoftphoneAccount.labels`). It was added because a `Call` had no
    field that can change without touching the live call; `UpdateCall` changes only the stored call record, on
    active and ended calls alike, and never the call itself, its SIP container, its status or its media. The
    WAITING call of a persistent listener or pooled caller (`NO_ONGOING_CALL`, not active), which `ListCalls`
    returns too, is refused with `FAILED_PRECONDITION` and `reason=call-not-started`.
  * The single RPCs answer every error as a gRPC status code. The batches take repeated single requests plus a
    `vtsi_project_name` and a batch-level `field_mask`, apply each entry on its own (not atomic) and report one
    `Update*Response` per entry in request order, with a failed entry's `error_message` prefixed by the gRPC status
    code name the single RPC would have answered (e.g. `NOT_FOUND: ...`) and an overall `error_message` summary. A
    batch is refused as a whole, nothing being written, with `INVALID_ARGUMENT` for a malformed
    `vtsi_project_name`, no entry, more than 1000 entries, a duplicate resource, a resource name that is
    malformed or whose project segment differs from `vtsi_project_name`, an entry with its own `field_mask`, or an
    unknown `field_mask` path; with `NOT_FOUND` for an unknown project; and with `PERMISSION_DENIED` when
    authorization denies the project. A well-formed name of the right project that names no resource is that
    entry's `NOT_FOUND`.
  * Authorization: the role that may start and stop the resource (`PROJECT_EXECUTOR` or higher on the project).
    The returned resource is redacted like `GetCaller` / `GetListener` / `GetCall` with `call_view = FULL`; writing
    back a redacted `common_services_config` whole overwrites the stored credentials with the withheld (empty)
    ones, so update a sub-path instead.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Updating, batch-cancelling and retrying
  scheduled callers.** Three new `Calls` RPCs:
  * `UpdateScheduledCaller(UpdateScheduledCallerRequest) returns (ScheduledCaller)`: changes the
    `scheduled_time` and/or `sip_caller_config.sip_headers` of a scheduled caller, the only updatable
    `update_mask` paths. Allowed only while it is `SCHEDULED_CALLER_STATUS_PENDING` (for a campaign's scheduled
    caller only while its campaign call is `NOT_STARTED`), otherwise `FAILED_PRECONDITION`
    (`reason=not-pending` / `reason=campaign-call-started`); the check and the write are atomic against the
    scheduler. Takes `update_mask` and `field_mask`.
  * `CancelScheduledCallers(CancelScheduledCallersRequest) returns (CancelScheduledCallersResponse)`: up to 1000
    names, each like `CancelScheduledCaller`, not atomic, one `CancelScheduledCallerResponse` per name in request
    order; a failed entry's `error_message` is prefixed with the gRPC status code name (`NOT_FOUND: ...`). The
    request is refused as a whole with the `Update*s` checks (malformed project, no entry, more than 1000,
    duplicates, a name of another project, an unknown `field_mask` path).
  * `RetryScheduledCaller(RetryScheduledCallerRequest) returns (ScheduledCaller)`: retries a
    `SCHEDULED_CALLER_STATUS_FAILED` scheduled caller by creating a NEW `PENDING` scheduled caller from its stored
    request, at the requested `scheduled_time` (unset: now), so the failed one stays as history. The two are
    linked by the new output-only `ScheduledCaller.retry_of_scheduled_caller_name = 13` and
    `retried_by_scheduled_caller_name = 14`. A FAILED scheduled caller is retried at most once (a repeat is
    `ALREADY_EXISTS`); a campaign's scheduled caller is refused (`FAILED_PRECONDITION`,
    `reason=campaign-scheduled-caller`), its campaign retries it.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Call statistics.** New RPC
  `Calls.GetCallStatistics(GetCallStatisticsRequest) returns (CallStatistics)`: over the calls of a project that a
  `CallFilter` matches, `total`, `active`, `sip_status_type_counts` (`SipStatusTypeCount`), `call_type_counts`
  (`CallTypeCount`), `ended_calls`, `total_duration_s` / `average_duration_s` (seconds, `double`),
  `redial_recommended`, `amd_verdict_counts` (`AmdVerdictCount`, from `Call.sip_status.amd_result.verdict`) and
  `transfer_outcome_counts` (`TransferOutcomeCount`, from `Call.last_transfer.outcome`). Counts are typed entry
  messages, one per value that occurs, ordered by enum number. Authorization as `ListCalls`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **State on `Caller` and `Listener`.** New
  output-only fields, set in the SHALLOW and FULL views (`vtsi_project_name` in every view): `Listener` gained
  `vtsi_project_name = 5`, `active = 6`, `sip_status_type = 7`, `created_at = 8`; `Caller` gained the same four
  plus `pooled = 9` and `campaign_name = 10` (the campaign of its latest campaign attempt, empty if none).
  `active` and `sip_status_type` carry the values of `CallResourceStatus` of the status streams. A listener is
  never pooled, so `Listener` has no `pooled` field. They are output only for `UpdateCaller` /
  `UpdateListener`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Idempotent transfers.**
  `TransferCallRequest.request_id = 8` with the semantics of `InviteToCallRequest.request_id`: scoped to the
  call, a repeat returns the first `TransferCallResponse` instead of transferring again, a reuse with other
  parameters is `INVALID_ARGUMENT` `reason=request-id-conflict`. Each `TransferCallsRequest` entry carries its own.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Richer call filtering and sorting.**
  `CallFilter` gained `map<string, string> labels = 18` (every entry must match, an empty value matches the key's
  presence; as `SoftphoneAccountFilter.labels`), `repeated string caller_names = 19` and `listener_names = 20`
  (OR-ed with each other), `optional bool redial_recommended = 21`, `repeated TransferOutcome transfer_outcomes =
  22` (`TRANSFER_OUTCOME_UNSPECIFIED` matches calls without a transfer) and `repeated int32 sip_port_numbers = 23`
  / `csi_port_numbers = 24`, which replace the string fields `sip_ports` / `csi_ports` (now
  `[deprecated = true]`, still honoured and OR-ed with the new ones). `ListCallsRequest` gained `CallSorting
  call_sorting = 7` (new message `CallSorting` with `CallSortingField` `NO_CALL_SORTING` / `SORT_CALL_BY_START_TIME`
  and the reused `VtsiProjectSortingMode`). The `start_time` / `end_time` window is documented precisely: a call
  matches when it started at or after `start_time` and ended at or before `end_time` (both inclusive; an active
  call never matches an `end_time`, a call without a start time never matches a `start_time`); it is not an
  overlap test. One new field carries the `optional` keyword and is declared in `presence/expected_optional.txt`:
  `CallFilter.redial_recommended`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Paging with `page_size` and `total_size`.**
  `int32 page_size` was added to `ListCallersRequest` (7), `ListListenersRequest` (5), `ListScheduledCallersRequest`
  (6) and `ListCallsRequest` (6): `0` means the server default of 25, above 1000 is clamped to 1000, negative is
  `INVALID_ARGUMENT`; it may differ between the pages of one listing. `int32 total_size = 3` was added to the four
  list responses: the exact number of matches across all pages, counted when the page was read. The page token
  rules are under Behaviour changes; the internal token format is no longer documented.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **More list filters.** `ListCallersRequest`
  gained `bool active_only = 8` and `repeated ondewo.sip.SipStatus.StatusType sip_status_types = 9`,
  `ListListenersRequest` `active_only = 6` and `sip_status_types = 7` (as the status stream requests);
  `ListScheduledCallersRequest` gained `string campaign_name = 7`, `google.protobuf.Timestamp scheduled_after = 8`
  (inclusive) and `scheduled_before = 9` (exclusive).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Stopping a selection of calls.**
  `StopAllCallsRequest` gained `CallFilter call_filter = 3`: unset stops every call as before; set, only the
  matching calls are stopped (see Compatibility before sending it).

#### Campaigns

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Campaign-level call defaults.** `Campaign`
  gained `CommonServicesConfig campaign_common_services_config = 18` and
  `SipCallerConfig campaign_sip_caller_config = 19`, the defaults of every call of the campaign. They are
  returned by `CreateCampaign`, `GetCampaign`, `UpdateCampaign`, `ListCampaigns`, `StartCampaign`,
  `StopCampaign`, `HardStopCampaign` and `ResumeCampaign`, and always left unset in
  `StreamCampaignStatusResponse.campaigns` and in the `campaign` of `AddCallersToCampaignResponse` /
  `AddScheduledCallersToCampaignResponse`. They are settable on `CreateCampaign` and on
  `CampaignAssignment.new_campaign`, and updatable through `UpdateCampaign` with the `update_mask` paths
  `campaign_common_services_config` / `campaign_sip_caller_config` or any nested sub-path of them (a path
  naming a message replaces it whole, a path naming a scalar, repeated or map field replaces exactly that
  field, a path naming a `oneof` member sets it when the request sets it and otherwise clears it only if it
  is the stored active member, and a path below a repeated or map field is `INVALID_ARGUMENT`). They are read
  LIVE whenever a campaign call is dispatched, retries included: the effective config of the call is a copy
  of the campaign's config with the call's own `StartCallerRequest` config merged over it by protobuf
  `MergeFrom` (the call wins for every field it sets; repeated fields are concatenated, the campaign's
  entries first; maps are merged by key). The one exception is the callee: `callee_id` is resolved once,
  when the call is added (the call's own, else the campaign's at that moment), stored as
  `CampaignCall.phone_number` and dialled by every attempt, so updating the campaign's `callee_id` affects
  only calls added afterwards (an `AddCallersToCampaign` / `AddScheduledCallersToCampaign` that took the
  default callee while such an update committed is refused with `ABORTED` and adds nothing). Unset campaign
  defaults change nothing; clearing every field of a default by sub-paths removes it, and a field of the
  update that no `update_mask` path names is neither written nor validated. Their credential-bearing fields
  are returned only to a caller authorization resolved a role for that may see the whole project
  (`SERVER_ADMIN`, `PROJECT_ADMIN`, `PROJECT_DEVELOPER`); everyone else, every caller with authorization
  disabled or only monitored included, receives the identity and routing fields only.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **The callers and calls of a campaign.**
  `Campaign` gained the output-only `repeated string campaign_callers = 20` and
  `bool campaign_callers_truncated = 21`: the resource names of the callers that placed at least one attempt of
  one of the campaign's calls (`CampaignCallAttempt.caller_name`, for calls added by `AddCallersToCampaign` and
  by `AddScheduledCallersToCampaign` alike; a `ScheduledCaller` is not a `Caller` and is not listed), deleted
  callers left out, ordered by the start of each caller's first attempt for the campaign, oldest first, and
  bounded to the first 1000 names (`campaign_callers_truncated` says whether there are more). The work is bounded
  as well: the server reads only the campaign's earliest 10000 attempts for it, and reports
  `campaign_callers_truncated` when the campaign reached that bound (10000 or more attempts). On `UpdateCampaign` and the lifecycle RPCs, whose change
  is applied first, a failed read of the callers does not fail the RPC: the two fields are then empty and `true`.
  Populated by
  `CreateCampaign` (empty), `GetCampaign`, `UpdateCampaign`, `StartCampaign`, `StopCampaign`, `HardStopCampaign`
  and `ResumeCampaign`, masked like any other path. `ListCampaigns` populates the two fields ONLY when its
  `field_mask` names them explicitly (an unset or empty mask leaves them empty) and then clamps `page_size` to 20,
  because up to 1000 names (~90 bytes each) per campaign would push a default page past gRPC's default 4 MiB
  message limit. Both are left empty in
  `StreamCampaignStatusResponse.campaigns` and in the `campaign` of the `Add*ToCampaign` responses. The complete,
  paginated listing is the new campaign selector of the list RPCs: `ListCallersRequest` gained
  `oneof campaign { string campaign_name = 5; string campaign_display_name = 6; }` (the same set of callers,
  returned as `Caller` resources with paging, `call_view` and `field_mask`), and `CallFilter` gained
  `oneof campaign { string campaign_name = 16; string campaign_display_name = 17; }` (the calls those attempts
  placed, as `Call` resources, combined with the other filters by AND). The display name is resolved within the
  request's `vtsi_project_name`; a campaign of another project, a malformed name or an empty display name sent
  as the set member is `INVALID_ARGUMENT` and an unknown campaign `NOT_FOUND`. `ListCallers` is ordered by the
  caller's uuid, ascending (as without a selector; `campaign_callers` holds the same set ordered by first
  attempt). The `page_token` of both listings is opaque and bound to the
  selector (and to every other filter of the listing): a token sent with another selector, or none, is rejected
  with `INVALID_ARGUMENT`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Calling windows for campaigns.** `Campaign`
  gained `CampaignCallingWindow calling_window = 22` and the output-only `bool outside_calling_window = 23`, with
  the new messages `CampaignCallingWindow` (`string time_zone = 1`, an IANA name; `repeated CallingWindowSlot
  slots = 2`; output-only `google.protobuf.Timestamp next_window_start = 3`) and `CallingWindowSlot`
  (`CallingWindowDayOfWeek day_of_week = 1`, `int32 start_minute = 2`, `int32 end_minute = 3`, minutes after local
  midnight, start inclusive, end exclusive) and the enum `CallingWindowDayOfWeek` (ISO numbering, Monday = 1;
  defined in `campaigns.proto` so no `google/type` import is needed). A campaign with a window starts calls
  (first attempts, retries, due scheduled calls) only inside a slot, in the window's time zone (daylight saving
  followed); outside every slot it stays `RUNNING` with `outside_calling_window = true` and starts nothing, and a
  running call is never ended by a slot ending. 1 to 50 slots, `0 <= start_minute < end_minute <= 1440`, no slot
  across midnight (split it), overlapping slots form their union; an invalid window is `INVALID_ARGUMENT`.
  Settable on `CreateCampaign` and `CampaignAssignment.new_campaign`, copied by `CloneCampaign`, updatable with the
  `update_mask` paths `calling_window`, `calling_window.time_zone` and `calling_window.slots`. Unset (the default)
  means at any time, as before. New events `VTSI_EVENT_CAMPAIGN_CALLING_WINDOW_OPENED` (520, attribute
  `window_end`) and `VTSI_EVENT_CAMPAIGN_CALLING_WINDOW_CLOSED` (521, attribute `next_window_start`).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Cancelling and retrying campaign calls.** New
  RPCs `Campaigns.CancelCampaignCalls` and `Campaigns.RetryCampaignCalls` with
  `CancelCampaignCalls{Request,Response}`, `RetryCampaignCalls{Request,Response}` and `CampaignCallRefusal`. Both
  take the campaign selector of `GetCampaign` (`name = 1` / `display_name = 2` plus `vtsi_project_name = 3`) and
  select calls by `repeated string campaign_call_names = 4`, `repeated CampaignCallState states = 5`, or both, at
  most 1000 calls per request (`remaining_count` reports what is left). Cancel turns `NOT_STARTED` /
  `RETRY_PENDING` calls into `CANCELLED` (their scheduled caller is cancelled with them) and, mirroring
  `CancelScheduledCaller`, refuses a call whose attempt is `DISPATCHING` / `IN_PROGRESS` (`reason=attempt-in-progress`)
  without hanging anything up; refusals are results, not errors. Retry puts `FAILED` / `CANCELLED` calls back to
  `RETRY_PENDING` (or `NOT_STARTED` when they never made an attempt) with `int32 additional_attempts = 6` more
  attempts (0 means 1, at most 10) and an optional `google.protobuf.Timestamp not_before = 7`; a `COMPLETED`
  campaign becomes `RUNNING` again, exactly as when calls are added to it. `CampaignCall.max_attempts` now reports
  the call's own raised limit for a requeued call. New event `VTSI_EVENT_CAMPAIGN_CALL_REQUEUED` (519);
  cancellations emit the existing `VTSI_EVENT_CAMPAIGN_CALL_CANCELLED`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Reading one campaign call.** New RPC
  `Campaigns.GetCampaignCall(GetCampaignCallRequest) returns (CampaignCall)`, with `string name = 1`
  (`projects/<project_uuid>/campaigns/<campaign_uuid>/campaign_calls/<campaign_call_uuid>`),
  `bool include_attempts = 2` and `google.protobuf.FieldMask field_mask = 3`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Cloning a campaign server side.** New RPC
  `Campaigns.CloneCampaign(CloneCampaignRequest) returns (Campaign)`: source selector `source_name = 1` /
  `source_display_name = 2`, `vtsi_project_name = 3` (source and clone share the project), `new_display_name = 4`,
  `bool include_calls = 5`, `repeated CampaignCallState call_states = 6`, `field_mask = 7` and
  `idempotency_key = 8`. The clone is `CREATED` with the source's settings, call defaults and calling window; the
  stored credentials of the call defaults are copied on the server, so they survive a clone although a
  `PROJECT_EXECUTOR` never sees them (a Get-then-Create round trip would copy the redacted values). With
  `include_calls`, the selected calls are copied as new `NOT_STARTED` calls with their own configuration and fixed
  `phone_number`; scheduled calls get new scheduled callers. Atomic. Emits `VTSI_EVENT_CAMPAIGN_CREATED` with the
  attributes `cloned_from` and `copied_call_count`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Idempotent campaign creation and forced
  deletion.** `CreateCampaignRequest` gained `string idempotency_key = 4` with the semantics of
  `AddCallersToCampaignRequest.idempotency_key` (a replayed campaign carries no call defaults).
  `DeleteCampaignRequest` gained `bool force = 6`: a `RUNNING`, `STOPPING` or `HARD_STOPPING` campaign is hard
  stopped and deleted once every hang-up is confirmed, the RPC waiting at most
  `ONDEWO_VTSI_CAMPAIGN_FORCE_DELETE_WAIT_S` (30 s) and otherwise answering `DEADLINE_EXCEEDED` with the hard stop
  in effect (repeat the request). Without `force` nothing changes.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **More campaign statistics and listing
  filters.** `CampaignStatistics` gained `google.protobuf.Duration average_connected_duration = 13` (mean connected
  time of finished, connected attempts) and `int32 answering_machine_detected = 14` (attempts in which an
  answering machine was detected). `ListCampaignCallsRequest` gained `repeated string phone_numbers = 11` (OR with
  `phone_number`), `repeated CampaignCallSource sources = 12`, `google.protobuf.Timestamp finish_time_min = 13` /
  `finish_time_max = 14`, `google.protobuf.Timestamp modified_since = 15`, `int32 min_attempts = 16` and
  `repeated string campaign_call_names = 17`. `CampaignFilter` gained `created_after = 4`, `created_before = 5`,
  `string created_by = 6` and `modified_since = 7`; `ListCampaignsRequest` gained `CampaignOrderBy order_by = 6`
  with the new enum `CampaignOrderBy` (`UNSPECIFIED` = newest first as before, `CREATED_AT_DESC`,
  `MODIFIED_AT_DESC`, `DISPLAY_NAME_ASC`; ties by `name`). The order is a property of the listing, so it is on the
  request rather than in the filter; a `page_token` is bound to it.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Typed stream end reasons.** New enum
  `StreamEndReason` (`UNSPECIFIED`, `MAX_DURATION`, `CLIENT_TOO_SLOW`, `SUBSCRIPTION_DELETED`,
  `SUBSCRIPTION_DISABLED`, `PROJECT_DELETED`, `SERVER_SHUTDOWN`), defined once in `campaigns.proto`, carried next
  to the free-text `end_reason` as `StreamCampaignStatusResponse.end_reason_type = 6` and
  `SubscribeVtsiEventsResponse.end_reason_type = 5`. `StreamCampaignStatusRequest` gained
  `repeated CampaignState states = 5`.

#### Events

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Webhook signatures.** `Webhook` gained the
  write-only `string signing_secret = 14` (32 to 256 printable ASCII characters, returned as `********`). With a
  secret, every request carries `X-Ondewo-Vtsi-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "<t>.<body>">`;
  for `ONDEWO_VTSI_WEBHOOK_SIGNING_ROTATION_GRACE_S` (24 h) after a rotation (`update_mask` path `signing_secret`)
  the header carries a second `v1` signed with the previous secret. Writing `********` keeps the secret, an empty
  string removes it. Every header the server sends is now documented at the `Events` service, including the new
  `X-Ondewo-Vtsi-Webhook`, `X-Ondewo-Vtsi-Redelivery` and `X-Ondewo-Vtsi-Test`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Event replay and redelivery from the
  journal.** `SubscribeVtsiEventsRequest` gained `google.protobuf.Timestamp start_time = 5`: the stream first
  replays the journaled events from that time, then continues live; mutually exclusive with `resume_token`
  (`INVALID_ARGUMENT`), `OUT_OF_RANGE` when older than `ONDEWO_VTSI_EVENT_JOURNAL_RETENTION_S` (24 h). New RPC
  `Events.RedeliverWebhookEvents` with `RedeliverWebhookEvents{Request,Response}`: sends journaled events to a
  webhook again, either by `repeated string event_ids = 2` or by a window `start_time = 3` / `end_time = 4` (the
  events the webhook's enabled subscriptions select), narrowed by `VtsiEventFilter filter = 5`; at most 1000 per
  request; the response reports `enqueued_count`, `not_in_journal_count`, `not_enqueued_count` and
  `next_start_time`. Needs `PROJECT_DEVELOPER`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Excluding events and new update events.**
  `VtsiEventSubscription` gained `repeated VtsiEvent excluded_events = 14` and `VtsiEventFilter` gained
  `bool all_events = 4` and `repeated VtsiEvent excluded_events = 5` (e.g. every event except
  `VTSI_EVENT_CALL_SIP_STATUS_CHANGED`). New events `VTSI_EVENT_CALL_UPDATED` (122), `VTSI_EVENT_CALLER_UPDATED`
  (207), `VTSI_EVENT_LISTENER_UPDATED` (307) and `VTSI_EVENT_SCHEDULED_CALLER_UPDATED` (405), each with the
  attribute `updated_fields`, for the 9.1.0 `Update*` RPCs.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Realistic webhook tests.**
  `TestWebhookRequest` gained `VtsiEvent sample_event = 2`: the test request is shaped like that real event, with
  placeholder values (all-zero uuids), the attribute `test=true` and the header `X-Ondewo-Vtsi-Test: true`.

#### Projects

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Project status detail, trunk registration
  and effective Asterisk version.** `VtsiProject` gained the output-only fields `string status_message = 18`
  (why the last deployment, undeploy or update failed; cleared by the next successful status change; secrets
  redacted), `google.protobuf.Timestamp status_changed_at = 19`,
  `TrunkRegistrationState trunk_registration_state = 20` and `string asterisk_version_effective = 21` (the
  ONDEWO Asterisk image tag the deployed container runs, i.e. the pinned `asterisk_version` or the server
  default at deployment time; empty when not deployed). The new enum `TrunkRegistrationState` has
  `TRUNK_REGISTRATION_STATE_UNSPECIFIED = 0` (not deployed or not observed yet), `_REGISTERED = 1`,
  `_UNREGISTERED = 2`, `_REJECTED = 3` and `_NOT_CONFIGURED = 4`; it reflects the last observation of
  `pjsip show registrations` on the running Asterisk and may lag by `ONDEWO_VTSI_ASTERISK_OBSERVER_INTERVAL_S`
  (default 30 s). `VtsiProjectStatus` gained `DEPLOY_FAILED = 8` (see Behaviour changes).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`UpdateVtsiProject` returns the project.**
  `UpdateVtsiProjectResponse` gained `VtsiProject vtsi_project = 3` (the project after the update, full view,
  redacted like `GetVtsiProject`), narrowed by the new `UpdateVtsiProjectRequest.field_mask = 3`.
  `GetVtsiProjectRequest` gained `google.protobuf.FieldMask field_mask = 3` as well; both follow the
  `field_mask` convention of this release.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Filtering and page size for
  `ListVtsiProjects`.** `ListVtsiProjectsRequest` gained `int32 page_size = 6` (`0` = the server default of
  25, clamped to 1000, negative = `INVALID_ARGUMENT`), `repeated VtsiProjectStatus statuses = 7`,
  `string display_name_contains = 8` (case-insensitive, at most 256 characters) and
  `google.protobuf.Timestamp created_after = 9` / `created_before = 10` (an inverted window is
  `INVALID_ARGUMENT`), combined with AND like `SoftphoneAccountFilter`. The default order is now documented:
  `display_name` ascending.

#### Logs

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Log counts, export and typed stream end.**
  * `ListCallLogsRequest.include_counts = 9` fills the new `ListCallLogsResponse.total_matching_count = 9`
    (`optional int64`) and `map<string, int64> count_by_level = 10` (keyed by the `ondewo.nlu.LogSeverity` value
    name) over the whole filtered history; both are upper bounds when `scope_limited_filters` is non-empty.
  * New RPC `Logs.ExportCallLogs(ExportCallLogsRequest) returns (stream ExportCallLogsResponse)` exports the
    matching entries oldest first as `LOG_EXPORT_FORMAT_TEXT` (the zero value `LOG_EXPORT_FORMAT_UNSPECIFIED`
    means TEXT), `_NDJSON` or `_CSV` (new enum `LogExportFormat`), with `include_metadata` choosing between
    timestamp/severity/message and every field. The same filter semantics and server-side secret redaction as
    `ListCallLogs` apply, content filters across the whole window; a bounded window (`start_time` AND
    `end_time`, start before end) is required. Chunks are at most 1 MiB; an export is capped at
    `ONDEWO_VTSI_LOG_EXPORT_MAX_ENTRIES` (default 1,000,000) entries and `ONDEWO_VTSI_LOG_EXPORT_MAX_BYTES`
    (default 1 GiB), reported by `truncated = true` on the last message (`last = true`); at most
    `ONDEWO_VTSI_LOG_MAX_CONCURRENT_EXPORTS` (default 2) exports per server, otherwise `RESOURCE_EXHAUSTED`.
  * New enum `LogStreamEndReason` (`UNSPECIFIED`, `ALL_CAPTURES_TERMINATED`, `MAX_DURATION`, `SERVER_SHUTDOWN`,
    `PERMISSION_REVOKED`, `CREDENTIALS_EXPIRED`) in the new `StreamCallLogsResponse.end_reason_code = 7`; the
    string `end_reason` stays as human-readable text.
  * `ListCallLogStreamsRequest` gained `int32 page_size = 5` (`0` = the server default of 25, clamped to 1000,
    negative = `INVALID_ARGUMENT`) and `repeated LogCaptureState capture_states = 6`; `GetCallLogStreamRequest`
    gained `google.protobuf.FieldMask field_mask = 3`; `CallLogStream` gained `string vtsi_project_name = 22`.
  * `CallLogFilter` gained `repeated int32 sip_port_numbers = 32`, `csi_port_numbers = 33` and
    `asterisk_port_numbers = 34` (1..65535); the string `sip_ports`, `csi_ports` and `asterisk_ports` are
    deprecated and still honoured (combined with the new fields by OR).

#### Softphones

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Softphone lock state, live registrations and
  idempotent creation.**
  * `SoftphoneAccount` gained the output-only `bool locked = 19`, `google.protobuf.Timestamp locked_at = 20` and
    `string locked_reason = 21` (an account locked by `RevokeSoftphoneCertificate` until
    `RotateSoftphoneCredentials`), and `SoftphoneAccountFilter` gained `optional bool locked = 8`.
  * New RPC `Softphones.GetSoftphoneRegistration(GetSoftphoneRegistrationRequest) returns
    (SoftphoneRegistration)` reads the current contacts of an account LIVE from the project's Asterisk:
    `SoftphoneRegistration{softphone_account_name, repeated SoftphoneContact contacts, observed_at}` with
    `SoftphoneContact{uri, user_agent, source_address, expire_time, double round_trip_ms, status}` and the new
    enum `SoftphoneContactStatus` (`UNSPECIFIED`, `AVAILABLE`, `UNAVAILABLE`, `NOT_QUALIFIED`, `UNKNOWN`).
    `FAILED_PRECONDITION` when the project is not `DEPLOYED`, `UNAVAILABLE` when its Asterisk cannot be
    queried. Requires `PROJECT_DEVELOPER`.
  * `CreateSoftphoneAccountRequest` gained `string idempotency_key = 3` (same key rules and retention as the
    `Calls` keys). Because the server keeps no copy of the one-time secrets, a retry with the same key and request
    does not replay them: it rotates the credentials of the account the first attempt created (like
    `RotateSoftphoneCredentials`) and returns NEW secrets, so a lost response is always recoverable and never
    leaves two valid secret sets. A retry for a deleted account is `NOT_FOUND`, for a locked account
    `FAILED_PRECONDITION` (a replay must not undo a revocation).

### Improvements

#### Calls

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`field_mask` on the scheduled-caller RPCs.**
  `google.protobuf.FieldMask field_mask` was added to `GetScheduledCallerRequest` (4), `StartScheduledCallerRequest`
  (4), `StartScheduledCallersRequest` (5) and `CancelScheduledCallerRequest` (3), with the convention of the
  "Partial responses" entries above; a `StartScheduledCallerRequest` that is an entry of `StartScheduledCallers` /
  `AddScheduledCallersToCampaign` must leave its own `field_mask` unset.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Project-checked Stop/Delete batches.**
  `string vtsi_project_name = 3` was added to `StopCallersRequest`, `DeleteCallersRequest`, `StopListenersRequest`
  and `DeleteListenersRequest`. When set, the batch is checked as a whole like the `Update*s` batches (malformed
  project, duplicates, a name of another project are `INVALID_ARGUMENT`, nothing is done); empty keeps the 9.0.0
  checks. The rule for single requests that carry both a resource name and a `vtsi_project_name` is documented
  once (`GetCallerRequest.vtsi_project_name`): a resource of another project is `NOT_FOUND`, never
  `INVALID_ARGUMENT`, so the answer does not confirm it exists elsewhere.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Typed participant end reason.** New enum
  `ParticipantEndReason` (`PARTICIPANT_END_REASON_UNSPECIFIED`, `_NO_ANSWER`, `_BUSY`, `_CHANNEL_UNAVAILABLE`,
  `_CALL_ENDED`, `_REMOVED`, `_HANGUP`, `_HANDED_OVER`, `_JOIN_FAILED`, `_TIMEOUT`) and
  `CallParticipant.end_reason_type = 11` beside the kept string `end_reason`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Documentation of `calls.proto` and
  `call_configs.proto`.** Every Start / Stop / Delete RPC (single and batch), `StopCall(s)`, `StopAllCalls`,
  `TransferCall(s)`, `RemoveCallParticipant` (unknown participant, participant of another call, idempotent on an
  already left or failed participant), `SetCallMediaControl`, the scheduled-caller RPCs, `GetCall` / `ListCalls`
  now document errors, idempotency (stopping an already stopped caller or listener is `NOT_FOUND`; `StopCall` of
  an ended call succeeds with `Call ... was not released`; deleting removes the call records with the resource),
  roles (`PROJECT_EXECUTOR`; call supervision `PROJECT_DEVELOPER` + `ENFORCE`), batch limits (1000), non-atomicity
  and events. Default orderings are documented (callers and listeners by uuid; scheduled callers by
  `scheduled_time`; calls by `start_time`, oldest first, calls without a start time last), as are the unset
  `call_view` (`SHALLOW`), the zero-value quirks of `CallView` (`MINIMUM = 0`) and `CallType` (`BOTH = 0`, never a
  stored call's type), the `StartCallers` / `StartListeners` responses (one entry per STARTED resource; failures
  only in the batch `error_message`) and the units of the duration fields. In `call_configs.proto`:
  `SipCallerConfig.callee_id` (required, at most 2048 characters, the phone-number pattern for values without a
  letter or `@`), `sip_headers` (at most 64 entries), `BaseServiceConfig.host` / `port` (1 to 65535),
  `RabbitMqConfig.port` (AMQP) and `port_2` (management port, `RABBIT_PORT_2`), the callback lists (validated but
  not executed by any component), the defaults of `InterruptionHandlingConfig.enabled` and
  `transcribe_on_disabled_interruptions` (both false), the endpointing-delay range (0 - 10) and the min &lt;= max
  rule (`INVALID_ARGUMENT`), the turn-detection prompts (no length limit, refused with `VAD` / `AUDIO_MODEL`) and
  `NluVtsiConfig.language_code` (not validated by VTSI). Stale copy-paste comments were replaced.

#### Campaigns

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`field_mask` on the campaign lifecycle RPCs.**
  `StartCampaignRequest`, `StopCampaignRequest`, `HardStopCampaignRequest` and `ResumeCampaignRequest` gained
  `google.protobuf.FieldMask field_mask = 5` (their responses and `Campaign.campaign_callers` already referred to
  one), with the convention of `GetCampaignRequest.field_mask`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Complete error, authorization and limit
  documentation for `Campaigns`.** `StreamCampaignStatus` documents its keep-alive
  (`ONDEWO_VTSI_STATUS_STREAM_KEEPALIVE_S`, 15 s), maximum duration (`ONDEWO_VTSI_STATUS_STREAM_MAX_DURATION_S`,
  3600 s) and the errors for malformed or foreign campaign names. The campaign limits are documented with their
  environment variables (`ONDEWO_VTSI_CAMPAIGN_MAX_CALLS` 100000, `..._DEFAULT_MAX_PARALLEL_CALLS` 1,
  `..._MAX_PARALLEL_CALLS_LIMIT` 1000, `..._MAX_ATTEMPTS_LIMIT` 10, `..._DEFAULT_RETRY_DELAY_S` 60 s, 1000 entries
  per `Add*ToCampaign` request), and so are the bounds of the `CampaignStatistics` counters. `DeleteCampaign`
  documents that `ListCalls` / `ListCallers` with the selector of a deleted campaign answer `NOT_FOUND`.
  `CAMPAIGN_START_MODE_UNSPECIFIED` keeps its released name; the docs now say what it means.

#### Events

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **`field_mask` on the subscription and webhook
  RPCs.** `CreateVtsiEventSubscriptionRequest` (3), `GetVtsiEventSubscriptionRequest` (2),
  `UpdateVtsiEventSubscriptionRequest` (3), `DeleteVtsiEventSubscriptionRequest` (2, paths of the response),
  `CreateWebhookRequest` (3), `GetWebhookRequest` (2), `UpdateWebhookRequest` (3) and `DeleteWebhookRequest` (2,
  paths of the response) gained `google.protobuf.FieldMask field_mask`, with the convention of
  `GetCampaignRequest.field_mask`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Every event attribute is documented.** Each
  `VtsiEvent` value now lists its attribute keys and the other `VtsiEventMessage` fields it sets, and the enum
  documents the value formats (base-10 counts, `true`/`false`, RFC 3339 UTC times, comma-separated
  `updated_fields`, campaign states without the `CAMPAIGN_STATE_` prefix) and the limits (20 attributes, 256
  characters per value). Documented, not changed: `phone_number` is in clear on call status and campaign call
  events, and the WARM transfer leg reports `mode` as `WARM` in upper case.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Complete error and authorization
  documentation for `Events`.** Every `Events` RPC lists its errors (`INVALID_ARGUMENT` including malformed names
  and mask paths, `NOT_FOUND`, `PERMISSION_DENIED`, `UNAUTHENTICATED`, `ABORTED`, `FAILED_PRECONDITION`,
  `OUT_OF_RANGE`, `RESOURCE_EXHAUSTED`, `UNAVAILABLE`), the service has an errors and an authorization section like
  `Campaigns`, and every request name field states its format. Webhook and subscription display names are
  documented as not unique, possibly empty and without a generated default. `WEBHOOK_HTTP_METHOD_UNSPECIFIED`
  keeps its released name and is documented as POST.

#### Projects

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **The `Projects` service is documented like
  `Softphones`.** A service description now states the error model (gRPC status codes; the
  `error_message` response fields are never set, on success or failure), authorization
  (`PROJECT_DEVELOPER` or higher for every RPC but `ListVtsiProjects`, which is open to every project role and
  lists only the caller's projects; `UNAUTHENTICATED` without a credential; `PERMISSION_DENIED` instead
  of `NOT_FOUND` for a project the caller holds no role on), the visibility of `sip_trunk_password` and the
  events emitted. Every RPC documents its errors, authorization and idempotency. `DeployVtsiProject` and
  `UndeployVtsiProject` are documented as synchronous (recommended client deadline: 3 minutes), idempotent
  on `DEPLOYED` / `UNDEPLOYED`, and `FAILED_PRECONDITION` while the project is `DELETING`; undeploying ends
  every call of the project and the softphone registrations with the container. `DeleteVtsiProject` documents
  its automatic undeploy. `UpdateVtsiProject` documents which changes are reloaded in place and which restart
  or redeploy the Asterisk and end every call.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Project field semantics.**
  `sip_trunk_password` is documented as stored and returned in clear (not write-only), with its update rule
  (empty keeps it without an `update_mask`, clears it with one); `max_callers` / `max_listeners` `0` means no
  capacity (not unlimited), exceeding them is `RESOURCE_EXHAUSTED` on the `Calls` RPCs and changing them on a
  deployed project redeploys it; `VtsiProject.asterisk_port` is documented as a copy of the authoritative
  `AsteriskConfigs.asterisk_port`. `CreateVtsiProjectRequest.error_message` is deprecated
  (`[deprecated = true]`, ignored). The quirks of `VtsiProjectSortingMode` (`ASCENDING = 0`) and of the
  unprefixed `VtsiProjectStatus` values (and `DELETED`, which is never returned) are documented rather than
  renamed. Comment fixes: the `ListVtsiProjects` RPC and request descriptions, the VTSI expansion (Virtual
  Telephone System Integration), the `UpdateVtsiProjectRequest` / `Response` titles and the
  `UndeployVtsiProjectRequest` name format.

#### Logs

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **The `Logs` service is documented like
  `Softphones`.** A service description states redaction, the error model and authorization
  (`PROJECT_DEVELOPER` or higher for every RPC). The limits are documented with their server variables:
  `max_lines` (`0` or negative = `ONDEWO_VTSI_LOG_DEFAULT_MAX_LINES`, default 5000; clamped to
  `ONDEWO_VTSI_LOG_HARD_MAX_LINES`, default 50000), `tail_lines` (negative = 0; clamped to the hard cap), the
  stream maximum duration (`ONDEWO_VTSI_LOG_STREAM_MAX_DURATION_S`, default 3600 s), the concurrent stream
  limit (`ONDEWO_VTSI_LOG_MAX_CONCURRENT_STREAMS`, default 16) and the absence of keep-alive messages.
  `DeleteCallLogs` documents its role, idempotency, that a time window alone is a valid filter, and its race
  with live capture (entries captured after the deletion are stored again). The mismatch of
  `GetCallLogStreamRequest.vtsi_project_name` and `name` is `INVALID_ARGUMENT`. `CallLogEntry.call` covers
  callers and listeners, `CallLogStream.voip_call_name` its three formats, and `ListCallLogStreams` its order
  (`capture_started_at`, newest first).

#### Softphones

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) **Softphone documentation.** The
  `Softphones` service states its authorization (`PROJECT_DEVELOPER` or higher for every RPC);
  `DeleteSoftphoneAccount` documents `FAILED_PRECONDITION` (deletion stored, Asterisk not updated), that it is
  not idempotent and never `ABORTED`; `RevokeSoftphoneCertificate` documents `FAILED_PRECONDITION` and
  `ABORTED`; `SoftphoneAccount.labels` states that a value is checked for its length only (at most 256
  characters), so control characters in values are accepted and returned verbatim, exactly as for
  `Call.labels`.

### Compatibility

Every addition is wire compatible with 9.0.0: apart from the `CampaignDisplayName` removal under Breaking
changes, no field was renumbered, retyped or removed, new fields take the next free number of their message,
new enum values take new numbers, and deprecated fields keep their number and type.

**`CommonServicesConfig`, `SipCallerConfig` and their building blocks moved to the new file
`ondewo/vtsi/call_configs.proto`.** The moved messages are `BaseServiceConfig`, `Credentials`, `NluVtsiConfig`,
`T2sVtsiConfig`, `S2tVtsiConfig`, `CommonServicesConfig`, `VoiceInteractionConfig`, `TurnDetectionConfig`,
`InterruptionHandlingConfig`, `ResponseTimingConfig`, `SoftTimeoutConfig`, `AnsweringMachineDetectionConfig`,
`SipBaseConfig`, `SipCallerConfig`, `CsiVtsiConfig`, `AudioObjectStorageConfig`,
`AudioObjectStorageServicesActivationConfig`, `MessageBrokerConfig`, `MessageBrokerServicesActivationConfig`,
`RabbitMqConfig`, `S2tVtsiCallbacks`, `NluVtsiCallbacks` and `T2sVtsiCallbacks`. The move was necessary because
`calls.proto` imports `campaigns.proto`, so `campaigns.proto` could not import `calls.proto` for the new
campaign defaults. Package, fully qualified names, field numbers and types are unchanged (verified: each
moved `DescriptorProto` is byte-identical), so the wire format and the JSON form do not change. Their
COMMENTS did change: 9.1.0 documents the moved messages in detail (see Improvements, Calls).
`calls.proto` re-exports the file with `import public "ondewo/vtsi/call_configs.proto";`: python's
`ondewo.vtsi.calls_pb2` keeps exposing every moved message (verified), and the descriptor of each moved message
now names `ondewo/vtsi/call_configs.proto` as its file (so `calls_pb2.DESCRIPTOR.message_types_by_name` no
longer lists them; look them up in `call_configs_pb2.DESCRIPTOR`). `import public` is honoured by python only.
Generated clients whose module layout follows the file (the javascript, typescript, nodejs and angular clients)
declare the moved messages in a new `call_configs_pb` module and NO LONGER in `calls_pb`: they must be
regenerated from this release as a whole, code must import the moved messages from `call_configs_pb`, and a
client whose public API lists the generated files by hand must add the new one (e.g.
`export * from './api/ondewo/vtsi/call_configs_pb.d'` in the nodejs client's `public-api.d.ts`, and the
equivalent entry in the angular client). `AsteriskConfig` stays in `calls.proto`.

**`calls.proto` now imports `projects.proto`** for `VtsiProjectSortingMode` (used by `CallSorting`). Clients
whose module layout follows the file (javascript, typescript, nodejs, angular) now load `projects_pb` from
`calls_pb`; nothing is re-exported.

**Rolling updates: send the new fields only to a 9.1.0 server.** A 9.0.0 server skips every new field as
unknown and answers every new RPC (`Update{Caller,Callers,Listener,Listeners,Call,Calls}`,
`UpdateScheduledCaller`, `CancelScheduledCallers`, `RetryScheduledCaller`, `GetCallStatistics`,
`CancelCampaignCalls`, `RetryCampaignCalls`, `GetCampaignCall`, `CloneCampaign`, `RedeliverWebhookEvents`,
`ExportCallLogs`, `GetSoftphoneRegistration`) with `UNIMPLEMENTED`. Ignored fields that are dangerous rather
than merely ineffective:

* **`validate_only` requests are EXECUTED for real**: a dry-run `StartCaller(s)`, `StartListener(s)`,
  `UpdateCaller(s)`, `UpdateListener(s)`, `CreateVtsiProject`, `UpdateVtsiProject` or `DeleteCallLogs` starts,
  writes or deletes.
* **`StopAllCallsRequest.call_filter` is ignored, so EVERY call of the project is stopped.**
* **`excluded_events` is ignored, so the excluded events are still delivered**; `start_time` on
  `SubscribeVtsiEvents` is ignored too, so the stream starts live without a replay.
* **A campaign selector on `ListCallers` / `ListCalls` is ignored, so it lists every caller / call of the
  project**, and the other new list filters (`active_only`, `sip_status_types`, `campaign_name`,
  `scheduled_after` / `scheduled_before`, the new `CallFilter` and `CallLogFilter` fields, the `ListVtsiProjects`
  and `ListCallLogStreams` filters) are ignored as well, so the listing returns the unfiltered set.
* `TransferCallRequest.request_id` is ignored, so a retried transfer transfers again; `CreateCampaignRequest`
  and `CloneCampaignRequest` `idempotency_key` and `DeleteCampaignRequest.force` are ignored; a replayed
  softphone `idempotency_key` creates nothing new but is answered `ALREADY_EXISTS`.

Otherwise: the campaign defaults and the calling window are dropped (no calling window is enforced), a
`field_mask` is ignored (every field is returned), `page_size`, `call_sorting` and `order_by` are ignored, no
webhook signature is sent, `include_counts` returns no counts, and a display-name campaign selector sent in the
new form reaches it as no campaign selector at all, so it can never be resolved to another campaign. It never
returns the new output fields (`campaign_callers`, `Call.labels`, `total_size`, the `Caller` / `Listener` state,
`end_reason_type`, the project status detail, ...). A client checks that the server is 9.1.0 or newer first,
e.g. that `GetVtsiProject` returns `status_changed_at`, or that a `GetCampaign` for a campaign known to have
placed calls carries `campaign_callers`.

*****************

## Release ONDEWO VTSI API 9.0.0

### Breaking changes

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Renamed
  `AsteriskConfigsFiles.sip_conf_file_string` to `pjsip_conf_file_string`. The `chan_sip` channel driver the
  old name referred to was removed in Asterisk 21; the configuration file an Asterisk 22 server reads is
  `pjsip.conf`, so the field carried a name that described a file no supported Asterisk parses. **Field
  number 1 and type `string` do not change and no `json_name` override is added**, so the change is binary
  wire-compatible in both directions and source-breaking only. The three sibling fields keep their names:
  `extensions.conf`, `queues.conf` and `modules.conf` exist unchanged under `res_pjsip` and only their
  CONTENT changes. The accessor that moves, per language, measured against the generated 8.7.x client trees:

  | Client | 8.7.x | 9.0.0 |
  | --- | --- | --- |
  | python | `sip_conf_file_string` attribute, constructor keyword and `ClearField` literal | `pjsip_conf_file_string` |
  | angular | `sipConfFileString` property (23 references) | `pjsipConfFileString` |
  | nodejs, typescript, js | `getSipConfFileString()` / `setSipConfFileString()`, `sipConfFileString` on `AsObject` | `getPjsipConfFileString()` / `setPjsipConfFileString()` |

  The field deliberately does NOT gain the `optional` keyword. On the create path `""` and unset are the
  same instruction — build the Asterisk configuration from the blueprint — so presence would add a third
  state that no server reads.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Eleven singular scalars in
  `ondewo/vtsi/calls.proto` gained the `optional` keyword, so that "the caller said nothing" stops being
  indistinguishable from "the caller said the default":
  `InterruptionHandlingConfig.transcribe_on_disabled_interruptions`,
  `TurnDetectionConfig.turn_detection_system_prompt`, `TurnDetectionConfig.turn_detection_user_prompt`,
  `AudioObjectStorageConfig.activate_audio_object_storage`,
  `AudioObjectStorageServicesActivationConfig.activate_s2t` and `.activate_t2s`,
  `MessageBrokerConfig.activate_message_broker`, and
  `MessageBrokerServicesActivationConfig.activate_s2t`, `.activate_nlu`, `.activate_t2s` and
  `.activate_sip`. Each keeps its field number and wire type; `optional` only adds explicit presence,
  compiling to a synthetic one-member oneof that exists in the descriptor and not on the wire. The listed
  fields are singular scalars only — a repeated or map field cannot take the keyword, a oneof member cannot
  take it, and a singular message field already has presence without it.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) The comment on
  `ScheduledCaller.call_name` lost the words "asterisk sip", matching its `Caller` and `Listener` siblings.
  Listed here only because it is a source-visible change: it moves no descriptor byte, measured — the
  descriptor set and the generated `calls_pb2.py` are byte-identical before and after it.

### New features

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `AsteriskConfigsVariables` gained two
  fields on the next free numbers, 7 and 8, making the SIP trunk's transport a per-project choice instead
  of a property of the image:
  * `SipTrunkTransport sip_trunk_transport = 7` — `SIP_TRUNK_TRANSPORT_UNSPECIFIED` (0),
    `SIP_TRUNK_TRANSPORT_TLS` (1), `SIP_TRUNK_TRANSPORT_UDP` (2), `SIP_TRUNK_TRANSPORT_TCP` (3). Unset ==
    `UNSPECIFIED` == `TLS`: **the zero value is the encrypted one**, so a caller that says nothing gets an
    encrypted trunk. The field takes no `optional` keyword, because an enum whose zero IS a documented
    `*_UNSPECIFIED` sentinel already carries the third state.
  * `optional string sip_trunk_source_cidr = 8` — the source address or CIDR the carrier sends from, e.g.
    `203.0.113.7/32`. REQUIRED when the transport is `UDP` or `TCP`, where the trunk is matched by source
    address rather than authenticated by a certificate, and ignored otherwise. A hostname is refused with
    `INVALID_ARGUMENT`: Asterisk drops a `type=identify` section whose `match=` does not resolve, and it
    does so silently, so an unresolvable name would read as a working trunk that never matches an inbound
    call. This one DOES take `optional`, so a validator can tell an explicit empty CIDR from nothing sent
    and refuse each by name, and so an `update_mask` can CLEAR it rather than assign `""`.

  Both are additive. An 8.x server decoding a 9.0.0 request skips them as unknown fields.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) New service `Softphones` in the new file
  `ondewo/vtsi/softphones.proto` (unreleased, in development): SIP accounts on a project's Asterisk for
  humans using a softphone such as Zoiper, each with its OWN SIP credentials and never one of the
  `ondewo000N` container accounts. Ten RPCs:
  * accounts: `CreateSoftphoneAccount`, `GetSoftphoneAccount` (`field_mask`), `UpdateSoftphoneAccount`
    (required `update_mask`; updatable paths `display_name`, `transport_security`, `enabled`,
    `max_contacts`, `labels`, `allowed_destinations`), `DeleteSoftphoneAccount`, `ListSoftphoneAccounts`
    (structured `SoftphoneAccountFilter` by transport security, enabled, labels, display-name and
    SIP-username substring and certificate-expiry window; `field_mask`; `page_size` / `page_token`;
    `SoftphoneAccountSorting`) and `RotateSoftphoneCredentials`;
  * certificates: `ListSoftphoneCertificates` (per account or per project, filtered by status and expiry
    window), `GetSoftphoneCertificate` and `RevokeSoftphoneCertificate`;
  * provisioning: `GetSoftphoneProvisioning`, returning server, port, TLS transport, outbound proxy, SIP
    identity, mandatory SDES-SRTP, codecs (`opus`, `alaw`, `ulaw`), the server CA to trust, the fingerprint
    of the client certificate to import and step-by-step Zoiper 5 instructions.

  `SoftphoneTransportSecurity` chooses per account between `CLIENT_CERTIFICATE` (mutual TLS on the
  project's internal TLS port, with a client certificate issued by a per-project SOFTPHONE CA) and
  `SERVER_TLS_ONLY` (the external TLS port, SIP digest only, for Zoiper editions without client-certificate
  support); the zero value means `CLIENT_CERTIFICATE`. **Secrets are returned exactly once**: the SIP
  password and the password-protected PKCS#12 bundle with the private key appear only in the
  `CreateSoftphoneAccount` and `RotateSoftphoneCredentials` responses (`SoftphoneCredentials`). Get, List
  and provisioning carry public material only (certificate PEM, CA PEM, SHA-256 fingerprint, serial,
  validity, status); a lost key or password is recovered by rotating it. Six new fields carry the
  `optional` keyword and are declared in `presence/expected_optional.txt`: `SoftphoneAccount.enabled`,
  `SoftphoneAccountFilter.enabled`, `SoftphoneAccountSorting.sorting_field` and `.sorting_mode`, and
  `page_token` of both list requests. Purely additive: no existing message, field or RPC changes.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Answering machine detection (AMD) for
  pooled persistent callers: `VoiceInteractionConfig.answering_machine_detection_config = 4` of the new
  message `AnsweringMachineDetectionConfig`, with the enums `AmdAction` (`AMD_ACTION_UNSPECIFIED`,
  `HANG_UP`, `DETECT_ONLY`, `LEAVE_VOICE_MESSAGE`) and `AmdSensitivity` (`AMD_SENSITIVITY_UNSPECIFIED`, `LOW`, `MEDIUM`, `HIGH`).
  Its nineteen singular fields carry the `optional` keyword (unset = the CSI container default, documented
  per field together with its valid range) and are declared in `presence/expected_optional.txt`; the two
  phrase lists are `repeated string`. Defaults: `active` false, `action` `HANG_UP`, `sensitivity` `LOW`,
  hang up on fax and network announcements, not on IVRs and call screening. A listener or a one-shot
  caller carrying the config is rejected with `INVALID_ARGUMENT`. `LEAVE_VOICE_MESSAGE` speaks the
  fulfillment of `voice_message_intent` (default: the welcome intent) once after the beep, waiting at most
  `voice_message_max_beep_wait_ms` (default 10000, 0 - 30000), and hangs up when it finished playing or at
  `voice_message_timeout_ms` after the verdict (default 30000, 5000 - 120000); a fax never gets a message.
  `keyword_detection_active` and `cadence_detection_active` (both default true) switch those detectors off
  next to `beep_detection_active`. `HANG_UP` stays the default because leaving a recorded message on a
  consumer's mailbox for marketing is consent-bound (e.g. § 7 UWG in Germany).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `Call` gained
  `optional bool redial_recommended = 19` and `optional string redial_reason = 20`, set only when AMD ended
  the call (`answering_machine` and `network_announcement` hung up on without a voice message recommend a
  redial; a left voice message and `fax` do not), and
  `optional string answering_machine_detection_end_description = 21`, the description of the call's
  terminal `OUTGOING_CALL_FINISHED` status (one of the four AMD descriptions documented on the field). The AMD
  verdict, cause and confidence of a call are read from the existing `Call.sip_status.amd_result`, so they
  need no field of their own. No call is redialled automatically.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `AsteriskConfigsVariables` gained two fields
  that make verifying the carrier's TLS certificate a per-project choice:
  * `optional string sip_trunk_ca_certificates_pem = 9` — the PEM bundle of the CA certificate(s) the
    carrier's TLS certificate chains to. Refused with `INVALID_ARGUMENT` for anything other than unexpired CA
    certificates (a private key in particular). Public data, not a secret.
  * `optional bool sip_trunk_verify_server = 10` — default false. Asterisk verifies the carrier's certificate
    chain and host name (`verify_server=yes`) only when this is true AND a CA bundle is given; true without a
    bundle is refused with `INVALID_ARGUMENT`. A bundle stored with verification off changes nothing on the
    trunk, so it can be staged before verification is switched on.

  Both apply only to the TLS trunk transport (a bundle, or verification switched on, is refused on a UDP or
  TCP trunk). Declared in `presence/expected_optional.txt`; purely additive.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) New service `Campaigns` in the new file
  `ondewo/vtsi/campaigns.proto`: a CAMPAIGN is a named set of outbound calls that VTSI places while keeping
  at most `max_parallel_calls` of them running at the same time (100 callers with `max_parallel_calls = 10`
  means at most 10 calls are set up or connected at any moment; the next starts when one ends).
  * CRUD: `CreateCampaign`, `GetCampaign`, `UpdateCampaign` (required `update_mask`; updatable paths
    `display_name`, `max_parallel_calls`, `max_attempts`, `retry_delay`, in every state), `DeleteCampaign`
    and `ListCampaigns` (`CampaignFilter` by state, display-name substring or exact display name;
    `page_size` / `page_token`).
  * Lifecycle: `StartCampaign`, `StopCampaign` (no new call is started, running calls finish),
    `HardStopCampaign` (running calls are hung up immediately; `HARD_STOPPED` only once every hang-up is
    confirmed) and `ResumeCampaign`. States: `CREATED`, `RUNNING`, `STOPPING`, `STOPPED`,
    `HARD_STOPPING`, `HARD_STOPPED`, `COMPLETED`.
  * Progress: `GetCampaignStatistics` (`CampaignStatistics`: `total`, `not_started`, `in_progress`,
    `retry_pending`, `completed`, `failed`, `cancelled`, `total_attempts`, `calls_retried`,
    `scheduled_not_due`, `progress_percent`) and `ListCampaignCalls` (`CampaignCall` with its state, SIP
    status type and description, attempts and, on request, the `attempt_history`).
  * Retries: `max_attempts` per campaign (default 1 = no retry, at most 10) and `retry_delay` (default
    60 s). A call counts as failed only after its last attempt; a failure that cannot succeed by repetition
    is never retried.
  * Names: resource name `projects/<project_uuid>/campaigns/<campaign_uuid>`; an empty `display_name`
    becomes `campaign-<campaign_uuid>`. Display names are unique per project, so every single-campaign RPC
    takes either the resource name or a `CampaignDisplayName`.
  * `StreamCampaignStatus`: a server-streaming snapshot of the project's campaigns followed by every change,
    optionally including campaign calls.

  Errors of the new RPCs are gRPC status codes, never `error_message` fields. Two new fields carry the
  `optional` keyword (`page_token` of `ListCampaignsRequest` and `ListCampaignCallsRequest`).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Two new `Calls` RPCs add callers to a
  campaign instead of starting them: `AddCallersToCampaign` (`AddCallersToCampaignRequest` /
  `AddCallersToCampaignResponse`) and `AddScheduledCallersToCampaign` (`AddScheduledCallersToCampaignRequest`
  / `AddScheduledCallersToCampaignResponse`). Each request carries a REQUIRED `CampaignAssignment
  campaign_assignment`: an existing campaign (by resource name or display name) or a new one (`new_campaign`),
  stored atomically, with `CampaignStartMode` choosing whether the campaign starts. The responses carry the
  `Campaign` and the created `campaign_call_names` (the scheduled variant also the
  `scheduled_caller_responses`), and `ScheduledCaller` gained `string campaign_name = 12`. `StartCallers` and
  `StartScheduledCallers` are unchanged against 8.7.x.
  Development builds of 9.0.0 carried the assignment as field 3 of `StartCallersRequest` /
  `StartScheduledCallersRequest` (and the campaign result as fields 4-5 / 3-4 of their responses). Those
  numbers and names are now `reserved`, and a server refuses a `StartCallers` / `StartScheduledCallers`
  request that still carries field 3 with `INVALID_ARGUMENT` instead of starting every caller.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `AsteriskConfigsVariables` gained
  `repeated string softphone_permit_cidrs = 11`: the source allow-list (IPv4/IPv6 CIDRs) of the project's
  softphone accounts on both TLS ports, i.e. of the external TLS port for softphones. Empty means the
  server's `ONDEWO_VTSI_ASTERISK_SOFTPHONE_PERMIT_CIDRS` (default: the private networks); that server value
  is a ceiling a project can only narrow, and an entry outside it is refused with `INVALID_ARGUMENT`.
  `CreateSoftphoneAccount` and `UpdateSoftphoneAccount` document it.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Three status streams on `Calls`:
  `StreamCallerStatus`, `StreamListenerStatus` and `StreamScheduledCallerStatus`, each sending a snapshot
  and then every changed `CallResourceStatus` (call, active flag, SIP status type and description, times,
  phone number, scheduled-caller state and campaign) in a `StreamCallResourceStatusResponse`.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) New service `Events` in the new file
  `ondewo/vtsi/events.proto`: every key event and status change of VTSI is one value of the new enum
  `VtsiEvent` (calls 1xx, callers 2xx, listeners 3xx, scheduled callers 4xx, campaigns 5xx, VTSI projects
  6xx, Asterisk 7xx, softphone accounts 8xx, the event system itself 9xx; 600 is reserved), delivered as a
  `VtsiEventMessage`.
  * Event subscriptions per project (which events, optionally narrowed by resource-name prefixes and
    campaign names, go to which webhooks): `CreateVtsiEventSubscription`, `GetVtsiEventSubscription`,
    `UpdateVtsiEventSubscription`, `DeleteVtsiEventSubscription`, `ListVtsiEventSubscriptions`.
  * Webhooks per project (an http(s) URL, `POST` or `PUT`, optional custom headers, a timeout):
    `CreateWebhook`, `GetWebhook`, `UpdateWebhook`, `DeleteWebhook`, `ListWebhooks` and `TestWebhook`.
    **Custom header values are write-only**: every RPC returns them as `********`, and an update that sends
    the mask keeps the stored value. Webhook delivery is best effort: at most a few retried requests per
    event, kept in memory, dropped rather than slowing a call down; de-duplicate by `event_id`.
  * `SubscribeVtsiEvents`: a server stream of the project's events, selected by a stored subscription or an
    inline `VtsiEventFilter`, resumable with `resume_token` within the server's journal retention.

  Five new fields carry the `optional` keyword (`page_token` of both list requests,
  `SubscribeVtsiEventsRequest.resume_token`, `VtsiEventMessage.sip_status_type` and
  `.previous_sip_status_type`). No new field is an `optional bool`, because ngx-grpc cannot send `false`
  for one; switches are plain bools whose zero value is the safe default (`disabled`) or enums whose
  `*_UNSPECIFIED` value is the documented default.

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Client idempotency keys for the five
  batch-creating `Calls` RPCs: `string idempotency_key` on `StartCallersRequest` (field 4),
  `StartListenersRequest` (3), `StartScheduledCallersRequest` (4), `AddCallersToCampaignRequest` (4) and
  `AddScheduledCallersToCampaignRequest` (4). A client that retries after a timeout or `UNAVAILABLE` (when the
  first attempt may in fact have succeeded) sends the same key and gets the FIRST attempt's response back
  instead of a second batch, whichever server replica the retry reaches. The key is scoped to the project and
  the RPC and retained by the server for 24 hours by default; the same key with a different request is
  `INVALID_ARGUMENT`, a retry while the first attempt still runs is `ABORTED` (retry later), and a failed
  first attempt stores nothing. A replayed response carries no `common_services_config`. Empty = no
  deduplication, byte-for-byte the previous behaviour. The single-resource RPCs take no key: their request
  messages are also the ITEMS of the batch requests, where a key would have no meaning; send a batch of one.
  No `optional` keyword (the empty string already means "no key"), so `presence/expected_optional.txt` is
  unchanged.

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Call control on `Calls`, five new RPCs:
  * `InviteToCall` / `RemoveCallParticipant`: invite a registered softphone account of the project into a
    connected call (`ParticipantMode` `CONFERENCE`, the default, or `MONITOR`), and hang a participant up
    again. `CallParticipant` carries the participant's id, account, mode, `ParticipantState`
    (`RINGING`, `JOINED`, `FAILED`, `LEFT`), times, end reason, inviter and `BotPolicyOnJoin`. The default
    policy is `KEEP`: Asterisk mixes caller, bot and participant and the bot keeps talking; `PAUSE` and
    `PAUSE_LISTENING` silence or deafen it while a participant rings or is joined. When the bot's leg ends
    every participant is hung up. Idempotent per `request_id`.
  * `SetCallMediaControl`: mute the bot of a connected call and/or stop it listening, as a desired level
    (`CallMediaSetting` `UNCHANGED` / `ON` / `OFF`, never a toggle); the response carries the effective
    `CallMediaControlState` and `changed`.
  * `StreamCallAudio` (bidirectional, native gRPC clients only) and `ListenCallAudio` (server stream,
    grpc-web safe): live call audio, LINEAR16 mono 20 ms frames at 8 or 16 kHz, LISTEN or TALK; TALK requires
    `take_over` (the bot is muted and deaf while the agent talks). Messages `StreamCallAudioConfig`,
    `CallAudioFrame`, `StreamCallAudioRequest`, `StreamCallAudioResponse`, `CallAudioStarted`,
    `CallAudioStats`, `CallAudioEnded`, `ListenCallAudioRequest`, enums `CallAudioMode`,
    `CallAudioEndReason`. Browsers get listen-only plus a softphone to talk.

  The supervision RPCs (`InviteToCall`, `SetCallMediaControl`, `StreamCallAudio`, `ListenCallAudio` and
  `TransferCall` / `TransferCalls`) require the role `PROJECT_DEVELOPER` or higher and the Keycloak auth mode
  `ENFORCE`; every action is audited. Refusals are real gRPC status codes with `reason=<token>` in the status
  details, documented per RPC.
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) Typed, truthful transfers.
  `TransferCallRequest` gained `CallTarget target = 4` (one of `phone_number` in E.164, `softphone_account_name`,
  `listener_name`, `listener_queue`; mutually exclusive with the legacy `transfer_id`, which is now validated
  against `^\+?[A-Za-z0-9._-]{1,64}$`), `TransferMode mode = 5` (`BLIND`, the default, or `WARM`: ring the
  target in first and leave only after it joined; Asterisk 22 only), `map<string, string> headers = 6`
  (`X-ondewo-*` only, delivered through the dialplan) and `int32 ring_timeout_s = 7`.
  `TransferCallResponse` gained `TransferOutcome outcome = 5` (`ACCEPTED`, `PENDING`, `TARGET_INVALID`,
  `REFER_REJECTED`, `TIMEOUT`, `CALL_ENDED`, `CALL_SCOPE_MISMATCH`, `SIP_UNREACHABLE`), `resolved_target = 6`,
  `sip_response_code = 7` and `error_reason = 8`. A refused REFER now keeps the call with the bot.
  `VtsiProject` gained `repeated string transfer_phone_number_allowlist = 17` (E.164 numbers or prefixes;
  empty = any E.164 number).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `Call` gained
  `CallMediaControlState media_control = 22`, `repeated CallParticipant participants = 23`,
  `CallTransferRecord last_transfer = 24` and `string sip_call_id = 25` (the per-call id minted by the call's
  SIP container; call control is refused as `call-not-yet-identified` until it is known).
* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `VtsiEvent` gained
  `VTSI_EVENT_CALL_PARTICIPANT_INVITED` (112), `_JOINED` (113), `_FAILED` (114), `_LEFT` (115),
  `VTSI_EVENT_CALL_BOT_MUTED` (116), `_BOT_UNMUTED` (117), `VTSI_EVENT_CALL_LISTENING_PAUSED` (118),
  `_LISTENING_RESUMED` (119), `VTSI_EVENT_CALL_AUDIO_STREAM_CONNECTED` (120) and `_DISCONNECTED` (121).
  `VTSI_EVENT_CALL_TRANSFER_INITIATED` (105) is emitted on BLIND acceptance or when a WARM target starts
  ringing, `VTSI_EVENT_CALL_TRANSFERRED` (106) at the terminal `Call transferred` edge, and
  `VTSI_EVENT_CALL_TRANSFER_FAILED` (107) whenever the call was kept.

  None of the call-control fields carries the `optional` keyword (tri-state enums instead, because ngx-grpc
  flattens presence), so `presence/expected_optional.txt` is unchanged. Purely additive: no field, enum
  value or RPC was renumbered or removed.

### Compatibility

**Binary wire-compatible in BOTH directions. Source-breaking in every language. This is a MAJOR release
because of the second sentence, not the first.** For a code-generating IDL the published contract is the
generated symbol set, not the encoding, and this release removes `sip_conf_file_string` and its four
accessor spellings from five languages at once.

What that buys the operator: no coordinated deploy, no client-before-server ordering, and no rewrite of any
stored protobuf payload. Measured with `grpc_tools.protoc` and protobuf 7.35.1, compiling the 8.7.0 and
9.0.0 trees into two independent descriptor pools: an `AsteriskConfigsFiles` carrying the same text
serialises to the same 14 bytes under either name, each side parses the other's bytes and re-serialises them
byte-identically.

Two things are NOT compatible, and neither raises anything at runtime.

The JSON key moves. No `json_name` override is added, so `protoc` derives it from the field name and it goes
from `sipConfFileString` to `pjsipConfFileString`. Any consumer that goes through `MessageToJson`,
`ParseDict` or a hand-written JSON mapping must move with it. An override was considered and rejected: with
the protobuf pin, `[json_name = "sipConfFileString"]` makes `ParseDict({"pjsipConfFileString": ...})` FAIL
while the old key keeps working — it SWAPS the accepted key rather than widening it, which reinstates the
name that lies in the one surface a human reads.

The presence change has a MIRROR, and there is no runtime detector for it. A 9.0.0 client that explicitly
sets one of the eleven fields to its default now puts bytes on the wire where 8.7.0 put none (`b''` becomes
`b'\x08\x00'` for a `bool`, and `MessageToJson` goes from `{}` to `{"activate_s2t": false}`). The mirror is
the risk: an 8.7.0 client that explicitly sets the default still sends NOTHING, and a 9.0.0 server reads
that as unset. The two cases are identical on the wire, so no server-side check can separate them —
regenerate a client against 9.0.0 before relying on an explicit default reaching the server as an explicit
default. For the same reason, a round trip of a 9.0.0 message through an un-regenerated SDK silently DROPS
presence, which is why all five clients are regenerated in one cycle.

One trap for anyone writing a test against this. On an 8.7.0 message `HasField` on these eleven fields
RAISES `ValueError: Field ... does not have presence` rather than returning `False`, so a test that probes
with `HasField` crashes on exactly the messages it is meant to classify. The detection signal is
`FieldDescriptor.has_presence`.

Three vendored API submodule pins do not move in this release: `ondewo-nlu-api` stays at `tags/7.1.0`,
`ondewo-s2t-api` at `tags/7.5.0` and `ondewo-t2s-api` at `tags/6.6.0`. `ondewo-sip-api` moves from
`tags/5.4.0` to `tags/5.5.0`. That sip-api change is purely additive against 5.4.0: answering machine detection
(`SipStatus.StatusType.OUTGOING_CALL_ANSWERING_MACHINE_DETECTED = 22`, non-terminal;
`AnsweringMachineDetectionResult`, `SipStatus.amd_result`, `SipEndCallRequest.end_reason` and `amd_result`,
the RPC `SipReportAnsweringMachineDetected`) and call control (`SipStatus.call_id`, `bot_muted`,
`listening_paused`, `call_audio_streams`, `sip_response_code`, `SipTransferCallRequest.outcome_timeout_ms`,
`END_CALL_REASON_TRANSFERRED`, the RPCs `SipSetCallMediaControl` and `SipStreamCallAudio`) and
`option idempotency_level = NO_SIDE_EFFECTS` on `SipGetSipStatus` and `SipGetSipStatusHistory`, and it means the vendored-proto
lockstep rule DOES fire: a consumer installing `ondewo-vtsi-client` next to `ondewo-sip-client` must take
the sip client generated from the same sip-api commit, or the last installed copy of `ondewo/sip` wins.

**Campaign enrollment fails closed during a rolling update.** A server replica that predates
`AddCallersToCampaign` / `AddScheduledCallersToCampaign` answers them with `UNIMPLEMENTED` and starts
nothing, so a campaign can never be dialled all at once by an old replica. Clients must NOT fall back to
`StartCallers` on `UNIMPLEMENTED`; retry later. The new `Campaigns` and `Events` services and the three
status streams answer `UNIMPLEMENTED` on an older replica too, which is harmless.

**Idempotency keys are ignored by an older server replica.** A replica that predates `idempotency_key`
skips it as an unknown field and runs the request, i.e. a retry reaching it during a rolling update behaves as
before this release. Deduplication is guaranteed once every replica runs a server that reads the key.

**`TransferCall` / `TransferCalls` are supervision RPCs now.** They require `PROJECT_DEVELOPER` or higher
and the auth mode `ENFORCE`; a technical user holding only `PROJECT_EXECUTOR` that transferred calls before
is refused with `PERMISSION_DENIED`. A call container deployed before the server had a call-control key
refuses the new call-control RPCs until it is recycled, and an older SIP image answers them as
`FAILED_PRECONDITION` `reason=sip-image-too-old`.

**Server behaviour documented in this release (no wire change).** `BaseServiceConfig.grpc_cert` is now
REQUIRED for the S2T, NLU and T2S configs of a call unless the VTSI server runs with
`ONDEWO_VTSI_ALLOW_INSECURE_UPSTREAM=True` (lab and CI only); an empty value is otherwise refused with
`FAILED_PRECONDITION` (`UPSTREAM_TLS_REQUIRED`). `UpdateWebhook` documents that moving a webhook's `url` to
another origin (scheme, host or port) while custom headers are stored requires re-sending `custom_headers`
with their real values (or an empty map) in the same request; the stored values never follow the url to a
new origin.

### Build

* [[OND233-367]](https://ondewo.atlassian.net/browse/OND233-367) `make presence_check` works out of the box.
  It needed `PRESENCE_PY` pointing at a python with `grpcio-tools`, and a plain `python3` without it failed
  with exit 2. With `PRESENCE_PY` unset it now runs through a `uv run --no-project` runner with a pinned
  `grpcio-tools`; `PRESENCE_PY` still overrides it. On a machine without index access, warm uv's cache once or
  set `PRESENCE_PY`.

*****************

## Release ONDEWO VTSI API 8.7.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Re-vendored against
  [ondewo-nlu-api 7.1.0](https://github.com/ondewo/ondewo-nlu-api/releases/tag/7.1.0) (was 7.0.0) and
  [ondewo-s2t-api 7.5.0](https://github.com/ondewo/ondewo-s2t-api/releases/tag/7.5.0) (was 7.4.0).
  `ondewo/vtsi/**` is **unchanged**: no VTSI message, field or RPC moves in this release, so a client
  built against 8.6.0 stays wire-compatible with one built against 8.7.0.
* What grows is the vendored surface this API re-exports, and exactly two files changed:
  `ondewo/s2t/speech-to-text.proto` gains the `VadMethod` and `TsdMethod` enums and the `Silero` and
  `WespeakerTsd` messages (voice-activity and turn-shift detection configuration), and
  `ondewo/nlu/rag.proto` gains `RagCrawlerIncrementalConfig`.
* **The rag change is wire-compatible but is NOT purely additive, and the distinction is worth
  stating rather than assuming.** Four fields of `RagCrawlerFilters` are re-declared with
  `[deprecated = true]` — `allow_internal_links` (3), `allow_social_media_links` (5),
  `allowed_paths` (8) and `disallowed_paths` (9). Every field NUMBER, name and type is preserved, so
  nothing on the wire changes and no number is reused; generated code gains deprecation markers only.
  The two path lists are superseded by `allowed_regex` / `disallowed_regex`, and the two booleans are
  documented upstream as having never had any effect.

### Why this release exists

* The consumers that vendor these protos alongside a service client — `ondewo-vtsi-client` next to
  `ondewo-nlu-client` and `ondewo-s2t-client` — must be regenerated from the SAME API versions those
  clients ship. Measured against the 8.6.0 client wheel: its `ondewo/nlu` tree differs from
  `ondewo-nlu-client` 7.1.2 in exactly `rag_pb2.py` / `.pyi`, and its `ondewo/s2t` tree differs from
  `ondewo-s2t-client` 7.5.0 in exactly `speech_to_text_pb2.py` / `.pyi`. Those are the same module
  paths in one site-packages, so the skew is resolved by install order rather than by an error.

*****************

## Release ONDEWO VTSI API 8.6.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Added the field `update_mask` to
  `UpdateVtsiProjectRequest`, a `google.protobuf.FieldMask` on the next free number, 2. Without it a field
  that has once been set can never be unset: `UpdateVtsiProject` merges the incoming project additively, so a
  scalar sent at its proto3 default is indistinguishable from a scalar the caller never mentioned and the
  stored value survives. The worked case is `AsteriskConfigs.asterisk_version` — once a project is pinned to
  an Asterisk image tag it stays pinned, which defeats the deploy-time fallback that is the whole point of
  leaving the field unset. The same mechanism blocked resetting `display_name`, `max_callers` and
  `max_listeners`, and clearing `nlu_agent_names`. Paths are field paths within `vtsi_project` and carry no
  leading `vtsi_project.` prefix, so the mask can be handed straight to the standard `FieldMask` merge
  helpers, which take paths relative to the message being merged. A path in the mask but absent from
  `vtsi_project` means CLEAR; a path absent from the mask leaves the field untouched; an unset or empty mask
  keeps the additive merge every earlier release performed.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Made
  `CsiVtsiConfig.activate_control_messages` `optional`. As a presence-less `bool` it read back as `false`
  whether the caller had switched control messages off or had said nothing at all, while the server's own
  default for the setting is on — so a caller that never mentioned control messages silently disabled them.
  `optional` adds the third state: unset now means "no preference expressed, keep the server default", which
  is a different instruction from an explicit `false`. It also makes an explicit `false` expressible for the
  first time, since a presence-less `false` puts no bytes on the wire at all.

### Compatibility

Wire-compatible in both directions; this is a MINOR release.

`update_mask` is additive. It takes field number 2 in a message that previously ended at 1, so an 8.5.0
server decoding an 8.6.0 request skips it as an unknown field and applies the additive merge it always
applied, and an 8.6.0 server reading an 8.5.0 request sees an empty mask, which means exactly that same
additive merge. A request that sends no mask is byte-identical to the 8.5.0 request. Because an older server
ignores the mask rather than rejecting it, a client must not send one until the server it talks to honours
it — a silently ignored mask reads as a successful clear that did not happen.

`activate_control_messages` keeps field number 6 and wire type `bool`; `optional` only adds explicit
presence, compiling to a synthetic one-member oneof (`_activate_control_messages`) that exists in the
descriptor and not on the wire. The encoding of `true` is byte-for-byte what 8.5.0 emitted. One asymmetry is
worth stating, because it constrains the server: an 8.5.0 client setting the field to `false` serialises
nothing, so an 8.6.0 server sees it as unset and will apply its default rather than `false`. That
ambiguity is the pre-existing defect and is not introduced here, but it is the reason the field cannot be
read as a plain tri-state until the clients are on 8.6.0. Note also that ngx-grpc flattens `optional` and
writes only truthy values, so an Angular caller can send `true` or nothing, but not `false`.

*****************

## Release ONDEWO VTSI API 8.5.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Gave `ScheduledCaller` a read and cancel
  surface. `StartScheduledCaller` and `StartScheduledCallers` created a named, persisted resource that no RPC
  could subsequently observe or withdraw, so a schedule that failed at fire time was — in the words of the
  server's own comment — "invisible to the client by construction". Three RPCs close that: `GetScheduledCaller`
  returns a single `ScheduledCaller`, matching `GetCaller` and `GetListener` in returning the bare resource
  rather than a wrapper; `ListScheduledCallers` pages a project's scheduled callers oldest `scheduled_time`
  first, with the same `page_token` / `next_page_token` contract as `ListCallers`, `ListListeners` and
  `ListCalls`; and `CancelScheduledCaller` withdraws one that has not fired yet.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Added `ScheduledCallerStatus`, the lifecycle
  of a scheduled caller: `PENDING`, `FIRING`, `DONE`, `FAILED`, `CANCELLED`. The members are prefixed
  (`SCHEDULED_CALLER_STATUS_*`) because proto3 enum members share the enclosing file's scope, matching
  `CallStatus` rather than the older unprefixed `CallView` and `CallType`.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Extended `ScheduledCaller` with six fields,
  numbers 6 to 11, leaving 1 to 5 byte-for-byte unchanged: `sip_caller_config` (the full caller configuration —
  field 3 `sip_config` carries only its `sip_base_config` half, so `callee_id` and `sip_headers` were dropped
  and the create response could not say who would be called), `status`, `vtsi_project_name`, `created_at`,
  `fired_at` and `error_message`. `created_at` and `fired_at` are message fields, which carry presence in
  proto3 without `optional`, so a pending row leaves `fired_at` unset rather than stamping epoch zero.
  `claimed_by` is deliberately **not** exposed: it is `<hostname>:<pid>` and would teach a tenant the server's
  internal topology while gaining them nothing.
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Fixed the two RPC comments on
  `StartScheduledCaller` and `StartScheduledCallers`, which were the same copy-pasted sentence and wrong for
  the singular form.

### Compatibility

Wire-compatible in both directions. The three new RPCs are additive; the six new `ScheduledCaller` fields use
previously unused numbers, so an older client decoding a newer message skips them and a newer client reading an
older server sees the defaults. `ScheduledCallerStatus` carries a zero member,
`SCHEDULED_CALLER_STATUS_UNSPECIFIED`, so an old client decoding a new status is not left without a value.

*****************

## Release ONDEWO VTSI API 8.4.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Added the field `next_page_token` to
  `ListCallersResponse`. `ListCallersRequest` has always accepted a `page_token`, but the response carried no
  way to return the next one, so `ListCallers` could not actually be paged: a caller either received the
  first page and had no means of asking for the second, or — worse — treated the first page as the complete
  set and silently under-counted. The field carries the same contract as its two siblings,
  `ListListenersResponse.next_page_token` and `ListCallsResponse.next_page_token`: a non-empty token means
  more results are available, and an empty token means the list is exhausted. It is a plain scalar rather
  than `optional` for exactly that reason — "no more results" and "no preference expressed" are not
  different states here, and the two sibling responses would otherwise disagree with this one on shape.
  Adding field number 2 to a message that previously ended at 1 is wire-compatible: an older client decoding
  a newer response skips the unknown field, and a newer client reading an older server sees the empty default,
  which is the correct "no further pages" answer

*****************

## Release ONDEWO VTSI API 8.3.0

### Improvements

* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Upgrade to ONDEWO NLU API [7.0.0](https://github.com/ondewo/ondewo-nlu-api/releases/7.0.0), ONDEWO S2T API [7.4.0](https://github.com/ondewo/ondewo-s2t-api/releases/7.4.0), ONDEWO T2S API [6.6.0](https://github.com/ondewo/ondewo-t2s-api/releases/6.6.0) and ONDEWO SIP API [5.4.0](https://github.com/ondewo/ondewo-sip-api/releases/5.4.0)
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Added `ondewo/vtsi/logs.proto` for container log capture and streaming
* [[OND211-2418]](https://ondewo.atlassian.net/browse/OND211-2418) Added the optional field `asterisk_version` to
  `AsteriskConfigs`. It carries the docker image tag of the ONDEWO Asterisk image a VTSI project should start
  (e.g. `alpine-3.18-18.20.2`), so the Asterisk version becomes a per-project setting instead of a server-wide one.
  The field is explicitly `optional`: leaving it unset keeps the server default
  (`ONDEWO_VTSI_ASTERISK_IMAGE_TAG`), while an empty string is rejected rather than silently treated as unset
* [[OND235-105]](https://ondewo.atlassian.net/browse/OND235-105) Added `VoiceInteractionConfig` with
  `TurnDetectionConfig`, `InterruptionHandlingConfig`, `ResponseTimingConfig` and `SoftTimeoutConfig`
  to `CommonServicesConfig` for fine-granular per-call configuration of turn detection,
  interruption (barge-in) handling and response timing

*****************

## Release ONDEWO VTSI API 8.2.0

### Improvements

* [[OND233-373]](https://ondewo.atlassian.net/browse/OND233-373) Upgrade to ONDEWO NLU API [6.7.0](https://github.com/ondewo/ondewo-nlu-api/releases/6.7.0), ONDEWO S2T API [7.2.0](https://github.com/ondewo/ondewo-s2t-api/releases/7.2.0) and ONDEWO T2S API [6.2.0](https://github.com/ondewo/ondewo-t2s-api/releases/6.2.0)

*****************

## Release ONDEWO VTSI API 8.1.0

### Improvements

* [[OND233-372]](https://ondewo.atlassian.net/browse/OND233-372) Upgrade to ONDEWO S2T API [6.1.0](https://github.com/ondewo/ondewo-s2t-api/releases/6.1.0)

*****************

## Release ONDEWO VTSI API 8.0.0

### Improvements

* [[OND233-372]](https://ondewo.atlassian.net/browse/OND233-372) Upgrade to ONDEWO NLU API [6.0.0](https://github.com/ondewo/ondewo-nlu-api/releases/6.0.0), ONDEWO S2T API [6.0.0](https://github.com/ondewo/ondewo-s2t-api/releases/6.0.0) and ONDEWO T2S API [6.0.0](https://github.com/ondewo/ondewo-t2s-api/releases/6.0.0) and ONDEWO SIP API [5.2.0](https://github.com/ondewo/ondewo-t2s-api/releases/5.2.0) libraries

*****************

## Release ONDEWO VTSI API 7.0.0

### Improvements

* [[OND233-366]](https://ondewo.atlassian.net/browse/OND233-366) Upgrade to ONDEWO NLU
  API [4.7.0](https://github.com/ondewo/ondewo-nlu-api/releases/4.7.0), ONDEWO S2T
  API [5.4.0](https://github.com/ondewo/ondewo-s2t-api/releases/5.4.0) and ONDEWO T2S API
  [5.3.0](https://github.com/ondewo/ondewo-t2s-api/releases/5.3.0) libraries

*****************

## Release ONDEWO VTSI API 6.9.0

### Improvements

* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Added `CallStatus`, `StopListener`, `StopListeners`,
  `StopCaller` and `StopCallers` for improved control over the Listeners and Callers
* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Added `CallView` to `ListCallersRequest`,
  `ListListenersRequest`, `GetCallerRequest` and `GetListenerRequest` for better control of data transfer amounts
* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Added platform to choose the NLU platform in the
  `NluVtsiConfig` for `DetectIntent` response generation

*****************

## Release ONDEWO VTSI API 6.8.0

### Improvements

* [[OND211-2162]](https://ondewo.atlassian.net/browse/OND211-2162) Updated to ONDEWO NLU
  API [5.0.0](https://github.com/ondewo/ondewo-nlu-api/releases/5.0.0)

*****************

## Release ONDEWO VTSI API 6.7.0

### Improvements

* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Updated dependencies to ONDEWO NLU
  API [4.9.0](https://github.com/ondewo/ondewo-nlu-api/releases/4.9.0), ONDEWO S2T
  API [5.6.0](https://github.com/ondewo/ondewo-s2t-api/releases/5.6.0) and ONDEWO T2S API
  [5.2.0](https://github.com/ondewo/ondewo-t2s-api/releases/5.2.0) and therefore removed `GetAudioFile`
  and `GetFullConversationAudioFile` from ONDEWO VTSI API since it is now
  in ONDEWO NLU API ([[OND21-2143]](https://ondewo.atlassian.net/browse/OND211-2143))
* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Added `CallFilter` to improving monitoring capabilities
  and filtering with `ListCallsRequest`
* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) Added `deployed_callers` and `deployed_listeners`
  to `VtsiProject`

### Bug Fixes

* [[OND233-341]](https://ondewo.atlassian.net/browse/OND233-341) `TransferCallRequest` should not have a repeated field
  `transfer_id`

*****************

## Release ONDEWO VTSI API 6.6.0

### Improvements

* [[OND233-335]](https://ondewo.atlassian.net/browse/OND233-335) - Add `DeleteCallers`, `DeleteCaller`, `DeleteListener`
  and
  `DeleteListeners`. Also added `nlu_session_name` to `Call` and added `CallType.SCHEDULED_CALLER`.

*****************

## Release ONDEWO VTSI API 6.5.0

### Improvements

* [[OND233-333]](https://ondewo.atlassian.net/browse/OND233-333) - Add associated NLU agents in `VtsiProject` and in
  `ListVtsiProjects`

*****************

## Release ONDEWO VTSI API 6.4.0

### Improvements

* [[OND233-332]](https://ondewo.atlassian.net/browse/OND233-332) - Added `ListCallers`, `GetCaller`, `ListListeners` and
  `GetListener`

### Breaking changes

* [[OND233-332]](https://ondewo.atlassian.net/browse/OND233-332) - Renamed `GetCallInfo` and `ListCallInfos` methods to
  `GetCall` and `ListCalls`

*****************

## Release ONDEWO VTSI API 6.3.0

### Improvements

* [[OND233-331]](https://ondewo.atlassian.net/browse/OND233-331) - Added `ListVtsiProjects` to list VTSI projects incl.
  the capabilities to sorting and for different views

*****************

## Release ONDEWO VTSI API 6.2.0

### Improvements

* [[OND233-323]](https://ondewo.atlassian.net/browse/OND233-323) - Updated Sip API 5.0.0

*****************

## Release ONDEWO VTSI API 6.1.0

### Improvements

* [[OND233-323]](https://ondewo.atlassian.net/browse/OND233-323) - Updated Sip API

*****************

## Release ONDEWO VTSI API 6.0.0

### Improvements

* [[OND233-323]](https://ondewo.atlassian.net/browse/OND233-323) - Added `VtsiProjectStatus`
* [[OND233-323]](https://ondewo.atlassian.net/browse/OND233-323) - Use `Timestamp` instead of double

*****************

## Release ONDEWO VTSI API 5.0.0

### Improvements

* Synchronize API Client Versions

*****************

## Release ONDEWO VTSI API 4.0.0

### Improvements

* Adjusted `TransferCalls` and `TransferCallsRequest`
* Upgraded to NLU API 2.13.0

*****************

## Release ONDEWO VTSI API 3.0.0

### New features

* New VTSI API release 3.0.0
* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Automated Release Process
* [[OND211-2039]](https://ondewo.atlassian.net/browse/OND211-2039) - Added pre-commit hooks and adjusted files tot them

*****************

## Release ONDEWO VTSI API 2.3.0

### New features

Added endpoints for minio data retrieval

*****************

## Release ONDEWO VTSI API 2.2.0

### New features

CSI configs can be passed like Rabbit mq configs

## Release ONDEWO VTSI API 2.1.0

### New features

CSI configs can be passed like MINIO configs

*****************

## Release ONDEWO VTSI API 2.0.0

### New features

Adaptation to new s2t and t2s configs

*****************

## Release ONDEWO VTSI API 1.1.0

### New features

* ServiceConfig extended with grpc_cert field

*****************

## Release ONDEWO VTSI API 1.0.0

### New features

* First stable version

### Improvements

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.4.0

### New Features

### Improvements

* Deleted unnecessary call logs
* New endpoint to start multiple calls added

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

[Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.3.1

### New Features

### Improvements

* Added sip prefix and name and passwords
* Changed timestamps and start/end times to doubles

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

[Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.3.0

### New Features

### Improvements

* Simplified the call initiation (no difference between listeners and callers)

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.2.3

### New Features

### Improvements

* Updated license

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.2.2

### New Features

### Improvements

* Updated README.

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.2.1

### New Features

* Fixed license header.

### Improvements

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.2.0

### New Features

* Move to GitHub!

### Improvements

* No longer closed source.

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************

## Release ONDEWO VTSI API 0.1.0

### New Features

* Refactored individual project APIs into separate repos.

### Improvements

* Easier to develop independently.

### Bug fixes

### Breaking Changes

### Known issues not covered in this release

* Harder to install apis under one heading-- this will be addressed at a later date.

### Migration Guide

* [Replace submodule](https://stackoverflow.com/a/1260982/7756727) in the client.

*****************
