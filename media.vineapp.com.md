Also known as vines.s3.amazonaws.com (?) in early versions.
# Uploads
## Upload Video
`PUT /upload/videos/(app version).mp4`

Request data: MP4 video data

Response data: X-Upload-Key header, which should be the final video URL.
## Upload Thumbnail
`PUT /upload/thumbs/(app version).mp4.jpg`

Request data: JPEG image data

Response data: X-Upload-Key header, which should be the final thumbnail URL.  
**Note:** This is no longer used in app versions 2.x.x (?) and later, as thumbnails are were updated to be automatically generated when a post is created from `/posts`.  
This was due to users being able to set a custom thumbnail by using a proxy.
## Upload Avatar
`PUT /upload/avatars/(app version).jpg`

Request data: JPEG image data

Response data: X-Upload-Key header, which should be the final avatar URL.