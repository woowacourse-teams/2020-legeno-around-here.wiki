# AWS S3를 이용한 이미지 업로드 기능 구현

### 옛날에는 어떻게 구현했을까?

- 이미지를 DB에 저장했다.
- MySQL에 'BLOB' (Binary Large OBject)라는 타입을 사용해서 구현했다.
- 그러나 이미지를 DB에 저장하기에는 너무 비효율적이다.
- 이미지는 보통 3~4MB가 넘는데 이걸 다 서버에 저장하기에는 파일 자체가 너무 컸다.

### DB에 저장하지 않는 방식은?

- 파일을 저장하는 클라우드 서비스를 이용하면 된다.
- AWS S3(Amazon Simple Storage Service)는 인터넷용 스토리지를 이용하자.
- 쉽게 말해서 AWS용 Dropbox 또는 구글 드라이브라고 보면 된다.
- 여기에 올리면 **이미지 URL**만으로 해당 이미지에 접근할 수 있다.

## 이미지 업로드를 하기 전에 이해해야될 것들

## AWS S3

- 파일을 업로드, 조회, 삭제, 다운로드할 수 있고 해당 파일에도 권한을 줄 수 있다
- S3는 Bucket으로 구성된다. S3는 여러 Bucket을 만들 수 있으며 Bucket은 최상위 폴더라고 보면 된다.
- Bucket안에 여러 폴더를 만들 수 있다.

### MIME 타입

- 어떤 것의 타입을 알려주기 위한 메커니즘
- 어떤 파일이든 MIME 타입이 있다.
- 매우 많은 MIME 타입이 있다. 당연하다. 파일의 타입이 많은 만큼 MIME 타입도 많겠지?
    - 예를 들어 이미지 파일은 `image/뭐시기` 이렇게 있다.
    - 대충 만든 txt 파일도 `file --mime-type hello.txt` 로 mime 타입을 확인할 수 있다.
- 여러 MIME 타입 중에 멀티 파트 타입이라는 것도 있다.
    - 멀티 파트 타입은 `multipart/form-data` 로 작성한다.
    - HTML Form의 내용을 전송할 때 사용하며 합성된 문서를 나타낸다.

> 파일 업로드를 위해 HTTP Header의 Content-Type에 `multiaprt/form-data` 타입을 작성한다.

> 즉, HTTP라는 프로토콜로 전송할 때 Content-Type에 작성하는 `multiaprt/form-data` 도 MIME 타입이며, 전송되는 jpg파일도 MIME 타입을 가지고 있다.

- [https://developer.mozilla.org/ko/docs/Web/HTTP/Basics_of_HTTP/MIME_types](https://developer.mozilla.org/ko/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

## 이미지 업로드 로직 설명

### PostService.class

```java
public PostResponse createPost(PostRequest postRequest) {
    Post post = postRepository.save(postRequest.toPost());
    List<Image> images = saveImages(postRequest, post);
    return PostResponse.of(post, images);
}

private List<Image> saveImages(PostRequest postRequest, Post post) {
		// 글만 작성하고 아무것도 업로드 하지 않으면 PostRequest의 images에 null이 들어감
		// 글만 작성했다면 emtpy List를 리턴해서 그대로 Response에 담음
    if (postRequest.isImagesNull()) {
        return Collections.emptyList();
    }
		// 이미지들을 꺼내서 Multipart 파일들을 map으로 돌게 함
    return postRequest.getImages().stream()
        .map(multipartFile -> imageService.save(multipartFile, post))
        .collect(Collectors.toList());
}
```

### ImageService.class

```java
public Image save(MultipartFile multipartFile, Post post) {
		// 확장자와 MIME 타입을 validate함
    validateImage(multipartFile);
		// validate된 얘들을 업로드 시킴
    String imageUrl = s3Uploader.upload(multipartFile, IMAGE_DIR);
		// 업로드된 imageUrl을 가지고 Image 엔티티를 만듦.
    Image image = new Image(multipartFile.getName(), imageUrl, post);
		// DB에 저장
    return imageRepository.save(image);
}
```

### S3Uploader.class

```java
public String upload(MultipartFile multipartFile, String dirName) {
		// AWS S3에 업로드하기 위해서는 multipartFile을 File로 convert해야함.
    File uploadFile = convert(multipartFile)
        .orElseThrow(() -> new IllegalArgumentException("MultipartFile -> File로 전환이 실패했습니다."));
    return upload(uploadFile, dirName);
}

private String upload(File uploadFile, String dirName) {
		// 같은 디렉토리에 넣기 위해 dirName을 받음
    String fileName = dirName + "/" + uploadFile.getName();
    String uploadImageUrl = putS3(uploadFile, fileName);
		// convert할 때 만들어진 파일을 삭제
    removeNewFile(uploadFile);
    return uploadImageUrl;
}

private String putS3(File uploadFile, String fileName) {
		// AWS S3에 전송하는 작업
    amazonS3.putObject(new PutObjectRequest(bucket, fileName, uploadFile)
				// 파일을 Public 하게 올리는 것
        .withCannedAcl(CannedAccessControlList.PublicRead));
    return amazonS3.getUrl(bucket, fileName).toString();
}

private void removeNewFile(File targetFile) {
		// 삭제한 걸 log로 남김
    if (targetFile.delete()) {
        logger.info("파일이 삭제되었습니다.");
    } else {
        logger.info("파일이 삭제되지 못했습니다.");
    }
}

private Optional<File> convert(MultipartFile file) {
    File convertFile = new File(Objects.requireNonNull(file.getOriginalFilename()));
    try {
				// 여기서 해당 파일을 만들 수 있는지 체크 + 파일이 만들어짐.
        if (convertFile.createNewFile()) {
            FileOutputStream fos = new FileOutputStream(convertFile);
            fos.write(file.getBytes());
            return Optional.of(convertFile);
        }
    } catch (IOException e) {
        logger.info("File을 읽고 쓰는데 실패했습니다!");
        throw new FileIOException("File을 읽고 쓰는데 실패했습니다!");
    }
    return Optional.empty();
}
```

### AWS S3.class

```java
@Configuration
// 이걸 써야 properties를 불러올 수 있음
@PropertySource("classpath:aws.properties")
public class AwsS3Config {

    @Value("${cloud.aws.s3.bucket}")
    private String bucket;

    @Value("${cloud.aws.s3.region}")
    private String region;

    @Value("${cloud.aws.credentials.accessKey}")
    private String accessKey;

    @Value("${cloud.aws.credentials.secretKey}")
    private String secretKey;

		// 외부 의존성을 Bean으로 등록해서 DI를 통해 주입할 수 있도록 함
    @Bean
    public AmazonS3 amazonS3Client() {
        AWSCredentials credentials = new BasicAWSCredentials(accessKey, secretKey);

        return AmazonS3ClientBuilder
            .standard()
            .withCredentials(new AWSStaticCredentialsProvider(credentials))
            .withRegion(region)
            .build();
    }

    @Bean
    public String bucket() {
        return bucket;
    }
}
```

### ImageExtension.class

```java
public enum ImageExtension {
		// 이미지 MIME에 대한 확장자
    JPG(".jpg"),
    JPEG(".jpeg"),
    GIF(".gif"),
    ICO(".ico"),
    SVG(".svg"),
    TIF(".tif"),
    TIFF(".tiff"),
    WEBP(".webp");

    private final String extension;

    ImageExtension(String extension) {
        this.extension = extension;
    }

    public static void validateImageExtension(MultipartFile file) {
        if (noneMatchImageExtension(file)) {
            throw new NotImageExtensionException(
                file.getOriginalFilename() + "은/는 이미지 파일에 맞는 확장자가 아닙니다!");
        }
    }

    private static boolean noneMatchImageExtension(MultipartFile file) {
        return Arrays.stream(ImageExtension.values())
            .noneMatch(imageExtension -> isSame(file, imageExtension.extension));
    }

		// 파일 이름를 LowerCase로 만든 후, 이미지 확장자로 끝나는 지 확인
    private static boolean isSame(MultipartFile file, String extension) {
        return Objects.requireNonNull(file.getOriginalFilename())
            .toLowerCase()
            .endsWith(extension);
    }
}
```

## 이미지 업로드를 하면서 생각한 몇 가지 이슈

### 이미지 파일을 validate할 때 MIME 타입으로 확인 vs 확장자로 확인

- [https://askubuntu.com/questions/7517/what-is-the-relationship-between-mime-types-and-file-extensions](https://askubuntu.com/questions/7517/what-is-the-relationship-between-mime-types-and-file-extensions)

> 둘 다 함. 확장자 먼저 확인하고 그 다음에 MIME 타입으로 확인

### AWS key는 public으로 배포하면 안 된다. 그렇다면 AWS 기능에 대한 테스트는 어떤 방식으로 해야하나?

- git 서브 모듈을 이용해서 AWS 키를 private 저장소에 저장할 수 있다.
- git 서브 모듈을 추후 적용, 지금은 Mocking해놓은 상태

### 파일의 MIME 타입을 확인하는 방법

- [https://www.baeldung.com/java-file-mime-type](https://www.baeldung.com/java-file-mime-type)
- [https://override1592.tistory.com/14](https://override1592.tistory.com/14)

### MultipartFile을 File 타입으로 바꾸는 방법

- [https://www.baeldung.com/spring-multipartfile-to-file](https://www.baeldung.com/spring-multipartfile-to-file)

### 참고 Reference

- [https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/dev/Welcome.html](https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/dev/Welcome.html)
- [https://zuminternet.github.io/ZUM-PILOT-WONOH/](https://zuminternet.github.io/ZUM-PILOT-WONOH/)
- [https://victorydntmd.tistory.com/334](https://victorydntmd.tistory.com/334)
- [https://github.com/rest-assured/rest-assured/wiki/Usage](https://github.com/rest-assured/rest-assured/wiki/Usage)
- [https://jojoldu.tistory.com/300](https://jojoldu.tistory.com/300)
- [https://kingbbode.tistory.com/39](https://kingbbode.tistory.com/39)

## TODO

- LocalStack을 이용해 AWS 테스트
- git 서브 모듈 적용
- AWS MultipartFile을 바로 AWS S3에 올릴 수 있는 방법이 있다
