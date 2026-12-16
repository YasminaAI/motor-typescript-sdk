# Reference
## VehicleLookups
<details><summary><code>client.vehicleLookups.<a href="/src/api/resources/vehicleLookups/client/Client.ts">listVehicleMakers</a>({ ...params }) -> YasminaaiApi.VehicleLookupItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns vehicle makers that have at least one model. Use the returned code when requesting a quote with a customs number.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vehicleLookups.listVehicleMakers({
    q: "Toyota"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetVehicleMakersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VehicleLookupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vehicleLookups.<a href="/src/api/resources/vehicleLookups/client/Client.ts">listVehicleModels</a>({ ...params }) -> YasminaaiApi.VehicleLookupItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns models belonging to the selected maker. The model code submitted in a customs-number quote must belong to its maker code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vehicleLookups.listVehicleModels({
    maker_code: 101,
    q: "Toyota"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetVehicleModelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VehicleLookupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vehicleLookups.<a href="/src/api/resources/vehicleLookups/client/Client.ts">listVehicleBodyTypes</a>({ ...params }) -> YasminaaiApi.VehicleLookupItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns body types accepted when requesting a quote with a customs number.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.vehicleLookups.listVehicleBodyTypes({
    q: "Toyota"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetVehicleBodyTypesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `VehicleLookupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Quotes
<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">showQuote</a>({ ...params }) -> YasminaaiApi.QuoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.showQuote({
    id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetQuoteRequestsIdRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">deleteQuote</a>({ ...params }) -> YasminaaiApi.DeleteQuoteRequestsIdResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.deleteQuote({
    id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.DeleteQuoteRequestsIdRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">listQuotes</a>({ ...params }) -> YasminaaiApi.PaginatedQuoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.listQuotes({
    owner_id: "1234567890",
    date_from: "2026-06-01",
    date_to: "2026-06-30",
    per_page: 10,
    include_aggregates: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetQuoteRequestsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">requestQuotes</a>({ ...params }) -> YasminaaiApi.QuoteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For getting prices with benefits. 
The Quote IDs can be used later to issue a policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.requestQuotes({
    otp: "1234",
    owner_id: "7001234567",
    authorized_person_id: "1012345678",
    email: "fleet@example.com",
    phone: "0500000000",
    car_sequence_number: "123456789",
    is_ownership_transfer: false,
    car_estimated_cost: 45000,
    car_model_year: 2024,
    drivers: [{
            owner_id: "2345678901",
            birthdate: "1990-03-15",
            driving_percentage: 100
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostQuoteRequestsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="/src/api/resources/quotes/client/Client.ts">uploadVehiclePhotos</a>({ ...params }) -> YasminaaiApi.PostQuoteRequestsIdAttachmentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads the five vehicle photos required for comprehensive cover and registers them with the insurance provider against the selected quote. Call it before requesting the payment OTP: the provider downloads and checks every image during this call, so a photo it cannot read is rejected while the customer can still retake it, rather than after they have paid. All five are required together — a partial set is rejected. The provider keeps the first set of photos it accepts for a vehicle, so a later upload for the same vehicle still returns 200 with `already_registered: true` and leaves the registered photos as they are. The quote_price_id must belong to a comprehensive quote. In the embedded flow, photos stored with Store vehicle photos for an embed session are registered by the embed itself; you do not call this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.quotes.uploadVehiclePhotos({
    front: fs.createReadStream("/path/to/your/file"),
    back: fs.createReadStream("/path/to/your/file"),
    right: fs.createReadStream("/path/to/your/file"),
    left: fs.createReadStream("/path/to/your/file"),
    chassis: fs.createReadStream("/path/to/your/file"),
    id: 11,
    quote_price_id: "quote_price_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostQuoteRequestsIdAttachmentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `QuotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## EmbedSessions
<details><summary><code>client.embedSessions.<a href="/src/api/resources/embedSessions/client/Client.ts">createEmbedSession</a>({ ...params }) -> YasminaaiApi.EmbedSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Requests quotes and opens an embeddable session on them in one call, and returns a URL to put in an iframe or a WebView. Takes everything Request Quotes takes, plus where the session will run.

The customer compares quotes, chooses add-ons, gives a payout account, uploads vehicle photos and verifies by OTP inside the embed. The issued policy and its payment link are handed back to your page or your app.

To show the quotes again after the hour is up, call this again with the same payload. The quote OTP stays valid for hours, so the customer is not asked to verify twice.

Register the sites and app links a session may be opened for in API Management first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.embedSessions.createEmbedSession({
    otp: "1234",
    owner_id: "7001234567",
    authorized_person_id: "1012345678",
    email: "fleet@example.com",
    phone: "0500000000",
    car_sequence_number: "123456789",
    is_ownership_transfer: false,
    car_estimated_cost: 45000,
    car_model_year: 2024,
    drivers: [{
            owner_id: "2345678901",
            birthdate: "1990-03-15",
            driving_percentage: 100
        }],
    platform: "web",
    parent_origin: "https://www.example.com"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostEmbedSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmbedSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.embedSessions.<a href="/src/api/resources/embedSessions/client/Client.ts">showEmbedSession</a>({ ...params }) -> YasminaaiApi.GetEmbedSessionsIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a session you created earlier, including its URL and whether it has expired.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.embedSessions.showEmbedSession({
    id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetEmbedSessionsIdRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmbedSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.embedSessions.<a href="/src/api/resources/embedSessions/client/Client.ts">storeVehiclePhotosForAnEmbedSession</a>({ ...params }) -> YasminaaiApi.PostEmbedSessionsIdPhotosResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Embedded flow only.** If your site or app already holds the five vehicle photos comprehensive cover needs, hand them over here after opening the session and before the customer opens the embed. The customer is then not asked to upload photos inside the frame: Yasmina registers this set with the insurance provider itself, against whichever quotation the customer picks.

Same files and limits as Upload vehicle photos, without a `quote_price_id`. The photos are checked and stored only; nothing is sent to the provider by this call. All five are required together, and calling it again replaces the stored set.

Do not use this from a server-to-server integration: there, upload the photos against the selected quote with Upload vehicle photos.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.embedSessions.storeVehiclePhotosForAnEmbedSession({
    front: fs.createReadStream("/path/to/your/file"),
    back: fs.createReadStream("/path/to/your/file"),
    right: fs.createReadStream("/path/to/your/file"),
    left: fs.createReadStream("/path/to/your/file"),
    chassis: fs.createReadStream("/path/to/your/file"),
    id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostEmbedSessionsIdPhotosRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmbedSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Policies
<details><summary><code>client.policies.<a href="/src/api/resources/policies/client/Client.ts">showPolicy</a>({ ...params }) -> YasminaaiApi.Policy</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Show a specific policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.policies.showPolicy({
    carPolicy: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetPoliciesCarPolicyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.policies.<a href="/src/api/resources/policies/client/Client.ts">listPolicies</a>({ ...params }) -> YasminaaiApi.PaginatedPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Listing requested policies
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.policies.listPolicies({
    date_from: "2026-06-01",
    date_to: "2026-06-30",
    include_aggregates: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.GetPoliciesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.policies.<a href="/src/api/resources/policies/client/Client.ts">issuePolicy</a>({ ...params }) -> YasminaaiApi.Policy</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For issuing a new policy
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.policies.issuePolicy({
    otp: "1234",
    quote_request_id: 123,
    quote_reference_id: "550e8400-e29b-41d4-a716-446655440000",
    quote_price_id: "550e8400-e29b-41d4-a716-446655440001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostPoliciesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OtPs
<details><summary><code>client.otPs.<a href="/src/api/resources/otPs/client/Client.ts">requestOtpForQuoteVerification</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a quote verification OTP to the provided email and phone number. The OTP remains valid for 8 hours and can be reused for multiple quote requests during that period. Requesting a new quote OTP invalidates the previous one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.otPs.requestOtpForQuoteVerification({
    email: "someone@example.com",
    phone: "0501234567",
    owner_id: "1012345678"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostQuoteOtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OtPsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.otPs.<a href="/src/api/resources/otPs/client/Client.ts">requestOtpForIssuingPolicy</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a separate policy issuance OTP. This OTP is valid for 15 minutes and must be submitted to POST /policies before it expires. The 8-hour quote OTP validity does not apply to policy issuance.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.otPs.requestOtpForIssuingPolicy({
    email: "someone@example.com",
    phone: "0501234567",
    owner_id: "1012345678",
    quote_request_id: 123,
    quote_reference_id: "550e8400-e29b-41d4-a716-446655440000",
    quote_price_id: "550e8400-e29b-41d4-a716-446655440001",
    iban: "SA0380000000608010167519"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `YasminaaiApi.PostIssueOtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OtPsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

