[googlevideo](../../../README.md) / [exports/protos](../README.md) / MediaHeader

# Interface: MediaHeader

Defined in: [protos/generated/video\_streaming/media\_header.ts:16](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L16)

## Properties

### headerId?

> `optional` **headerId?**: `number`

Defined in: [protos/generated/video\_streaming/media\_header.ts:17](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L17)

***

### videoId?

> `optional` **videoId?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:18](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L18)

***

### itag?

> `optional` **itag?**: `number`

Defined in: [protos/generated/video\_streaming/media\_header.ts:19](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L19)

***

### lmt?

> `optional` **lmt?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:20](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L20)

***

### xtags?

> `optional` **xtags?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:21](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L21)

***

### segmentByteRangeStart?

> `optional` **segmentByteRangeStart?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:22](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L22)

***

### compressionType?

> `optional` **compressionType?**: [`CompressionType`](../enumerations/CompressionType.md)

Defined in: [protos/generated/video\_streaming/media\_header.ts:23](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L23)

***

### isInitializationSegment?

> `optional` **isInitializationSegment?**: `boolean`

Defined in: [protos/generated/video\_streaming/media\_header.ts:24](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L24)

***

### segmentNum?

> `optional` **segmentNum?**: `number`

Defined in: [protos/generated/video\_streaming/media\_header.ts:25](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L25)

***

### bitrateBps?

> `optional` **bitrateBps?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:26](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L26)

***

### startMs?

> `optional` **startMs?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:27](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L27)

***

### durationMs?

> `optional` **durationMs?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:28](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L28)

***

### formatId?

> `optional` **formatId?**: [`FormatId`](FormatId.md)

Defined in: [protos/generated/video\_streaming/media\_header.ts:29](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L29)

***

### segmentLengthBytes?

> `optional` **segmentLengthBytes?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:30](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L30)

***

### timeRange?

> `optional` **timeRange?**: [`TimeRange`](TimeRange.md)

Defined in: [protos/generated/video\_streaming/media\_header.ts:31](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L31)

***

### segmentLmt?

> `optional` **segmentLmt?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:32](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L32)

***

### offsetFromStartOfSegment?

> `optional` **offsetFromStartOfSegment?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:36](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L36)

@TODO: unsure if this is 17

***

### partialBytesToReturn?

> `optional` **partialBytesToReturn?**: `string`

Defined in: [protos/generated/video\_streaming/media\_header.ts:40](https://github.com/LuanRT/googlevideo/blob/3909ef1bba9c1df15bc15cf67c91662252061acf/protos/generated/video_streaming/media_header.ts#L40)

@TODO: unsure if this is 18
