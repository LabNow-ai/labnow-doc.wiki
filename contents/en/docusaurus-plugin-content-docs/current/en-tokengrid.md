---
sidebar_position: 3
id: tokengrid
slug: /tokengrid
---
# TokenGrid

TokenGrid connects LabNow to model providers using your own provider API key (BYOK). Your provider bills model calls under its own prices and terms.

:::note Availability

TokenGrid is still in development. Provider connections, model discovery and routing, and key management have yet to open to the public. The model setup steps below apply only in Console environments where model access is enabled. [TokenGrid release status](https://labnow.ai/portal/en/tokengrid/)

Virtual keys and API calls from external clients require separate enablement. This access is off by default.

:::

## Connect and test a model

1. In **Console → Token → Model Services**, choose an available provider preset or **Connect a compatible service**. Enter the provider's API endpoint and your own API key.
2. Read the provider's model catalog if the connection supports it. In **My models**, choose a model from the catalog or enter its upstream model ID manually, then save it.
3. Select **Test call**, then **Send test request** to check whether the selected model responds. The test sends a real request to your provider and may incur a charge.

You can test and bind a model without entering prices when you have no monetary budget limit. If you set a monetary limit, the model needs valid pricing before it can be called or bound to a Lab.

## Use the model in a Lab

Select **Use in a Lab** from the model page, or open **Create Lab**. Choose an OpenClaw or Hermes template, select the saved model under **Automatic model access**, and create the Lab. The binding lets the Lab call the selected model through the platform. [Lab templates](en-lab-templates)

## Review usage and set limits

In **Budget and limits**, choose the allowed models and set a budget, a budget period, or limits on requests and tokens per minute. Open **Usage** to review the current budget counter, daily token usage, and request records. Console cost estimates may lag or omit some charges. Check your model provider's bill for actual charges.

## External clients and virtual keys

When your Console environment enables external client access, open **Token → Virtual keys**. A virtual key is issued by LabNow for your external client. It is separate from the provider key entered under **Model Services**.

Choose the models the virtual key may call and set its expiry. Copy the key when it is created, then configure your client with that key, the Base URL shown in Console, and the full model ID. You can revoke the key from the same page.

The external API supports OpenAI-compatible `GET /models` and non-streaming text via `POST /chat/completions`. For chat requests, set `stream` to `false` and include `max_tokens` between 1 and 4096. Streaming, tool calls, and multimodal input are unavailable in this interface.
