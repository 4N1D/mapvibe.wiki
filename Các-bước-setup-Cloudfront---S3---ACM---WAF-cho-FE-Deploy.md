Bước 1: Tạo S3 bucket với các policy và câu lệnh
  # Tạo bucket
  aws s3 mb s3://mapvibe-static-assets --region us-east-1

  # Block public access (CloudFront sẽ access thay vì public)
  aws s3api put-public-access-block \
    --bucket mapvibe-static-assets \
    --public-access-block-configuration \
      "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

  # Enable versioning
  aws s3api put-bucket-versioning \
    --bucket mapvibe-static-assets \
    --versioning-configuration Status=Enabled

  # Enable encryption
  aws s3api put-bucket-encryption \
    --bucket mapvibe-static-assets \
    --server-side-encryption-configuration \
      '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'

  # Tạo bucket
  aws s3 mb s3://mapvibe-photos --region us-east-1

  # Block public access
  aws s3api put-public-access-block \
    --bucket mapvibe-photos \
    --public-access-block-configuration \
      "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

  # Enable versioning
  aws s3api put-bucket-versioning \
    --bucket mapvibe-photos \
    --versioning-configuration Status=Enabled

  # Enable encryption
  aws s3api put-bucket-encryption \
    --bucket mapvibe-photos \
    --server-side-encryption-configuration \
      '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  
  echo "" | aws s3 cp - s3://mapvibe-photos/restaurants/.keep
  echo "" | aws s3 cp - s3://mapvibe-photos/users/.keep
  echo "" | aws s3 cp - s3://mapvibe-photos/reviews/.keep
  echo "" | aws s3 cp - s3://mapvibe-photos/temp/uploads/.keep
Bước 2: Tạo Cloudfront distribution

aws cloudfront create-origin-access-control \
    --origin-access-control-config \
      "Name=mapvibe-photos-oac,
       Description=OAC for photos,
       SigningProtocol=sigv4,
       SigningBehavior=always,
       OriginAccessControlOriginType=s3"

Bước 2.1: Tạo file cloudfront-config.json trong thư mục infrastructure/s3-cloudfront
Nội dung: 
  {
    "CallerReference": "mapvibe-2025-11-26",
    "Comment": "MapVibe CDN - Static Assets + Photos",
    "Enabled": true,
    "DefaultRootObject": "index.html",
    "Origins": {
      "Quantity": 2,
      "Items": [
        {
          "Id": "S3-StaticAssets",
          "DomainName": "mapvibe-static-assets.s3.us-east-1.amazonaws.com",
          "OriginAccessControlId": "STATIC_OAC_ID_HERE",
          "S3OriginConfig": {
            "OriginAccessIdentity": ""
          }
        },
        {
          "Id": "S3-Photos",
          "DomainName": "mapvibe-photos.s3.us-east-1.amazonaws.com",
          "OriginAccessControlId": "PHOTOS_OAC_ID_HERE",
          "S3OriginConfig": {
            "OriginAccessIdentity": ""
          }
        }
      ]
    },
    "DefaultCacheBehavior": {
      "TargetOriginId": "S3-StaticAssets",
      "ViewerProtocolPolicy": "redirect-to-https",
      "AllowedMethods": {
        "Quantity": 2,
        "Items": ["GET", "HEAD"]
      },
      "Compress": true,
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
    },
    "CacheBehaviors": {
      "Quantity": 1,
      "Items": [
        {
          "PathPattern": "/photos/*",
          "TargetOriginId": "S3-Photos",
          "ViewerProtocolPolicy": "redirect-to-https",
          "AllowedMethods": {
            "Quantity": 2,
            "Items": ["GET", "HEAD"]
          },
          "Compress": true,
          "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
        }
      ]
    },
    "CustomErrorResponses": {
      "Quantity": 2,
      "Items": [
        {
          "ErrorCode": 404,
          "ResponsePagePath": "/index.html",
          "ResponseCode": "200",
          "ErrorCachingMinTTL": 300
        },
        {
          "ErrorCode": 403,
          "ResponsePagePath": "/index.html",
          "ResponseCode": "200",
          "ErrorCachingMinTTL": 300
        }
      ]
    },
    "PriceClass": "PriceClass_100"
  }
Thay thế:
  - STATIC_OAC_ID_HERE → OAC ID cho static assets
  - PHOTOS_OAC_ID_HERE → OAC ID cho photos

Bước 2.2: Nhập lệnh tạo distribution
aws cloudfront create-distribution \
    --distribution-config file://infrastructure/cloudfront-config.json \
    --output json > infrastructure/cloudfront-output.json

Bước 3: Cấu hình bucket policies
Bước 3.1: Lấy thông tin cần thiết:
# Lấy AWS Account ID
  aws sts get-caller-identity --query Account --output text

# Lấy Distribution ARN
  aws cloudfront get-distribution --id YOUR_DISTRIBUTION_ID \
    --query 'Distribution.ARN' --output text

Lưu lại:
  - Account ID (12 digits)
  - Distribution ARN (dạng arn:aws:cloudfront::123456789012:distribution/E2ABCDEFGHIJK)

Bước 3.2: Tạo policy cho static assets bucket
Tạo file infrastructure/s3-cloudfront/static-bucket-policy.json:
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCloudFrontServicePrincipal",
        "Effect": "Allow",
        "Principal": {
          "Service": "cloudfront.amazonaws.com"
        },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::mapvibe-static-assets/*",
        "Condition": {
          "StringEquals": {
            "AWS:SourceArn": "YOUR_DISTRIBUTION_ARN"
          }
        }
      }
    ]
  }
Thay thế YOUR_DISTRIBUTION_ARN

Bước 3.3: Apply Policy cho Static Assets
aws s3api put-bucket-policy \
    --bucket mapvibe-static-assets \
    --policy file://infrastructure/s3-cloudfront/static-bucket-policy.json

Bước 3.4: Tạo Policy cho Photos Bucket
Tạo file infrastructure/s3-cloudfront/photos-bucket-policy.json:
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCloudFrontServicePrincipal",
        "Effect": "Allow",
        "Principal": {
          "Service": "cloudfront.amazonaws.com"
        },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::mapvibe-photos/*",
        "Condition": {
          "StringEquals": {
            "AWS:SourceArn": "YOUR_DISTRIBUTION_ARN"
          }
        }
      },
      {
        "Sid": "AllowLambdaUpload",
        "Effect": "Allow",
        "Principal": {
          "Service": "lambda.amazonaws.com"
        },
        "Action": [
          "s3:PutObject",
          "s3:PutObjectAcl"
        ],
        "Resource": "arn:aws:s3:::mapvibe-photos/*"
      }
    ]
  }
Thay thế YOUR_DISTRIBUTION_ARN

Bước 3.5: Apply Policy cho Photos Bucket
  aws s3api put-bucket-policy \
    --bucket mapvibe-photos \
    --policy file://infrastructure/s3-cloudfront/photos-bucket-policy.json

## Bước 3.6: Verify Policies Applied
### Check static-assets bucket policy
`aws s3api get-bucket-policy --bucket mapvibe-static-assets`
### Check photos bucket policy
`aws s3api get-bucket-policy --bucket mapvibe-photos`

# Bước 4: Cấu hình bucket policies
## 4.1. Lấy thông tin cần thiết
### Lấy AWS Account ID
`aws sts get-caller-identity --query Account --output text`
### Lấy Distribution ARN
`aws cloudfront get-distribution --id YOUR_DISTRIBUTION_ID \
    --query 'Distribution.ARN' --output text`
Lưu lại:
  - Account ID (12 digits)
  - Distribution ARN (dạng arn:aws:cloudfront::123456789012:distribution/E2ABCDEFGHIJK)

***

###  4.2. Tạo Policy cho Static Assets Bucket <br>
Tạo file infrastructure/static-bucket-policy.json:
`  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCloudFrontServicePrincipal",
        "Effect": "Allow",
        "Principal": {
          "Service": "cloudfront.amazonaws.com"
        },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::mapvibe-static-assets/*",
        "Condition": {
          "StringEquals": {
            "AWS:SourceArn": "YOUR_DISTRIBUTION_ARN"
          }
        }
      }
    ]
  }`
<br>
Thay thế YOUR_DISTRIBUTION_ARN bằng ARN từ bước 4.1
###  4.3. Apply Policy cho Static Assets
`aws s3api put-bucket-policy \
    --bucket mapvibe-static-assets \
    --policy file://infrastructure/static-bucket-policy.json`
#### 4.4. Tạo Policy cho Photos Bucket <br>
`
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowCloudFrontServicePrincipal",
        "Effect": "Allow",
        "Principal": {
          "Service": "cloudfront.amazonaws.com"
        },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::mapvibe-photos/*",
        "Condition": {
          "StringEquals": {
            "AWS:SourceArn": "YOUR_DISTRIBUTION_ARN"
          }
        }
      },
      {
        "Sid": "AllowLambdaUpload",
        "Effect": "Allow",
        "Principal": {
          "Service": "lambda.amazonaws.com"
        },
        "Action": [
          "s3:PutObject",
          "s3:PutObjectAcl"
        ],
        "Resource": "arn:aws:s3:::mapvibe-photos/*"
      }
    ]
  }
`
<br>
Thay thế YOUR_DISTRIBUTION_ARN bằng ARN từ bước 4.1
### 4.5. Apply Policy cho Photos Bucket
`
  aws s3api put-bucket-policy \
    --bucket mapvibe-photos \
    --policy file://infrastructure/photos-bucket-policy.json
`

# Bước 4: Upload Frontend Build lên S3
Mục tiêu:

  - Build ứng dụng Vite
  - Upload build files lên S3 bucket mapvibe-static-assets
  - Cấu hình cache headers phù hợp
  - Test CloudFront distribution

  Commands:

  1. Build ứng dụng Vite:
  cd apps/web
  bun run build

  2. Upload assets lên S3 (JS, CSS, images với long-term cache):
  aws s3 sync dist/ s3://mapvibe-static-assets/ \
    --delete \
    --cache-control "public, max-age=31536000, immutable" \
    --exclude "index.html" \
    --exclude "*.map"

  Giải thích:
  - --delete: Xóa files cũ không còn trong build mới
  - --cache-control "public, max-age=31536000, immutable": Cache 1 năm (vì Vite hash filenames)
  - --exclude "index.html": Bỏ qua index.html (upload riêng với cache ngắn hơn)
  - --exclude "*.map": Không upload source maps (production không cần)

  3. Upload index.html riêng (với no-cache để SPA routing hoạt động):
  aws s3 cp dist/index.html s3://mapvibe-static-assets/ \
    --cache-control "no-cache, must-revalidate"

  Giải thích:
  - index.html không được cache để CloudFront luôn lấy version mới nhất
  - Quan trọng cho SPA routing (404 → index.html)

  Verification:

  1. Check files đã upload chưa:
  aws s3 ls s3://mapvibe-static-assets/ --recursive

  2. Test CloudFront distribution:
  curl -I https://d1oasw0quh6m55.cloudfront.net

  Kết quả mong đợi:
  HTTP/2 200
  content-type: text/html
  x-cache: Miss from cloudfront
