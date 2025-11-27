{
    "CallerReference": "mapvibe-2025-11-26",
    // Unique ID để identify distribution này
    // Nếu tạo 2 distribution cùng config, cần CallerReference khác

    "Comment": "MapVibe CDN - Static Assets + Photos",
    // Ghi chú giúp bạn nhớ distribution này để làm gì

    "Enabled": true,
    // true = distribution hoạt động
    // false = distribution bị disable (vẫn tính phí)

    "DefaultRootObject": "index.html",
    // Khi user truy cập /
    // CloudFront sẽ serve index.html (dùng cho SPA)
    // Nếu không có cái này, user truy cập / sẽ bị 403 error
  }

  ---
  2. Origins - Nguồn dữ liệu

  "Origins": {
    "Quantity": 2,
    // CloudFront sẽ fetch từ 2 sources

    "Items": [
      {
        "Id": "S3-StaticAssets",
        // Unique ID để reference trong behaviors
        // Có thể đặt tên bất kỳ

        "DomainName": "mapvibe-static-assets.s3.us-east-1.amazonaws.com",
        // S3 bucket endpoint
        // Format: {bucket-name}.s3.{region}.amazonaws.com

        "OriginAccessControlId": "STATIC_OAC_ID_HERE",
        // OAC ID từ bước 2.1
        // CloudFront dùng cái này để authenticate với S3
        // Thay thế STATIC_OAC_ID_HERE bằng actual ID

        "S3OriginConfig": {
          "OriginAccessIdentity": ""
          // Để trống (dùng OAC thay vì OAI - cách mới hơn)
        }
      },

      {
        "Id": "S3-Photos",
        // Origin thứ 2 cho user-uploaded photos
        // Cấu trúc giống, chỉ khác bucket name và OAC ID

        "DomainName": "mapvibe-photos.s3.us-east-1.amazonaws.com",
        "OriginAccessControlId": "PHOTOS_OAC_ID_HERE",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  }

  Tóm lại Origins:
  CloudFront có 2 "cánh tay":
  ├─ Cánh 1: Kết nối S3-StaticAssets
  └─ Cánh 2: Kết nối S3-Photos

  ---
  3. DefaultCacheBehavior - Rule mặc định

  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-StaticAssets",
    // User yêu cầu / hoặc /assets/...
    // CloudFront fetch từ origin "S3-StaticAssets" (bucket static-assets)

    "ViewerProtocolPolicy": "redirect-to-https",
    // User access http://mapvibe.com
    // → CloudFront redirect thành https://mapvibe.com
    // Options: "allow-all", "https-only", "redirect-to-https"

    "AllowedMethods": {
      "Quantity": 2,
      "Items": ["GET", "HEAD"]
      // Chỉ cho phép GET (lấy file) và HEAD (check metadata)
      // Không cho POST/PUT/DELETE (không cần upload ở đây)
    },

    "Compress": true,
    // CloudFront tự động gzip compress response
    // js: 100KB → 25KB, css: 50KB → 10KB
    // Tiết kiệm bandwidth 60-80%

    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
    // Quyết định bao lâu cached trước khi refresh từ S3
    // CachingOptimized:
    //   - index-abc123.js → cache 1 năm (filename có hash, không đổi)
    //   - index.html → cache 1 ngày (có thể update, cần check mới)
  }

  Quy trình:
  User: https://mapvibe.com/assets/index-abc123.js
    ↓
  CloudFront DefaultCacheBehavior:
    - TargetOriginId = S3-StaticAssets
    - Check cache: Có nó rồi? → Return ngay
    - Không có? → Fetch từ S3, cache 1 năm
    ↓
  Return to user

  ---
  4. CacheBehaviors - Rules đặc biệt

  "CacheBehaviors": {
    "Quantity": 1,
    // Có 1 rule đặc biệt

    "Items": [
      {
        "PathPattern": "/photos/*",
        // Rule này áp dụng cho URLs như:
        // /photos/restaurants/R_001/main.jpg
        // /photos/users/U_001/avatar.jpg
        // /photos/reviews/REV_001/photo-1.jpg

        "TargetOriginId": "S3-Photos",
        // Photo URLs fetch từ origin "S3-Photos" (bucket photos)
        // DefaultCacheBehavior fetch từ S3-StaticAssets
        // CacheBehavior này override nó

        "ViewerProtocolPolicy": "redirect-to-https",
        // Giống DefaultCacheBehavior

        "AllowedMethods": { "Quantity": 2, "Items": ["GET", "HEAD"] },
        // Giống DefaultCacheBehavior

        "Compress": true,
        // Compress photos (JPEG lợi ít, nhưng PNG thì lợi)

        "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
        // Caching strategy giống static assets
        // TTL 1 năm (photos URL có timestamp, không đổi)
      }
    ]
  }

  Quy trình:
  User request URL:
    / → DefaultCacheBehavior → S3-StaticAssets
    /assets/... → DefaultCacheBehavior → S3-StaticAssets
    /photos/... → CacheBehavior → S3-Photos ← Rule này override!

  ---
  5. CustomErrorResponses - Error Pages

  "CustomErrorResponses": {
    "Quantity": 2,

    "Items": [
      {
        "ErrorCode": 404,
        // Khi S3 trả về 404 (file không tìm thấy)

        "ResponsePagePath": "/index.html",
        // Thay vào đó, serve /index.html

        "ResponseCode": "200",
        // User thấy status code 200 (success)
        // Không phải 404 (không tìm thấy)

        "ErrorCachingMinTTL": 300
        // Cache error response 5 phút
        // Nếu user access /invalid-page, CloudFront cache quyết định này 5 phút
      },

      {
        "ErrorCode": 403,
        // 403 = Access Denied (S3 permission issue)

        "ResponsePagePath": "/index.html",
        "ResponseCode": "200",
        "ErrorCachingMinTTL": 300
        // Giống 404 - serve index.html thay vì error
      }
    ]
  }

  Tại sao cần cái này?

  Vì React SPA:
  User: https://mapvibe.com/place/hanoi-restaurant
    ↓
  CloudFront tìm file /place/hanoi-restaurant
    ↓
  S3: "File không tìm thấy" (404)
    ↓
  CustomErrorResponses: Ah, là SPA! Serve /index.html
    ↓
  React Router xử lý route /place/hanoi-restaurant

  Nếu không có CustomErrorResponses:
  User: https://mapvibe.com/place/hanoi-restaurant
    ↓
  CloudFront: 404 Not Found
    ↓
  Blank page

  ---
  6. PriceClass - Chi phí

  "PriceClass": "PriceClass_100"
  // PriceClass_100 = Sử dụng servers ở Bắc Mỹ + Châu Âu
  // Options:
  //   - PriceClass_All (toàn bộ thế giới) - $$$
  //   - PriceClass_100 (Bắc Mỹ + Châu Âu) - $$
  //   - PriceClass_200 (+ Châu Á Thái Bình Dương) - $$$
  // Khuyên PriceClass_100 cho MVP (rẻ nhất)

  ---
  Tóm tắt Config này làm gì:

  ┌─ User: https://mapvibe.com/assets/index.js
  │   ↓
  ├─ CloudFront DefaultCacheBehavior
  │   ↓
  ├─ TargetOriginId: S3-StaticAssets
  │   ↓
  ├─ Fetch từ S3 bucket: mapvibe-static-assets
  │   ↓
  ├─ Cache 1 năm (CachingOptimized)
  │   ↓
  ├─ Gzip compress
  │   ↓
  └─ Return to user

  ┌─ User: https://mapvibe.com/photos/restaurants/R_001/main.jpg
  │   ↓
  ├─ CloudFront CacheBehavior (/photos/*)
  │   ↓
  ├─ TargetOriginId: S3-Photos
  │   ↓
  ├─ Fetch từ S3 bucket: mapvibe-photos
  │   ↓
  ├─ Cache 1 năm
  │   ↓
  └─ Return to user

  ┌─ User: https://mapvibe.com/place/hanoi-restaurant (SPA route)
  │   ↓
  ├─ CloudFront tìm /place/hanoi-restaurant trên S3
  │   ↓
  ├─ S3: 404 Not Found
  │   ↓
  ├─ CustomErrorResponses: Serve /index.html instead
  │   ↓
  ├─ React Router xử lý route
  │   ↓
  └─ Show restaurant detail