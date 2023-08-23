# 📝Back-End

### ✔️ Purpose

To provide a user management service with basic member management functions and to store data collected through communication between Arduino devices.

### Why Springboot❓

Compared to other backend frameworks, it is oriented toward POJO programming using only pure Java, which allows for easy and flexible expansion without being tied to external library changes.

In addition, the principle of IoC and DI allows us to receive objects from the outside rather than create them ourselves, making internal modifications flexible. As I am not yet familiar with the architecture, I thought that there would be many parts to expand or modify as I organize the project, so I needed a framework that allows for flexible changes.

---

### 📋 API Specification

Swagger documentation

[http://localhost:5000/swagger-ui/index.html#/](http://localhost:5000/swagger-ui/index.html#/)

---

## 🔧Functions

---

### 👨‍👧‍👦 Manage Members

- Sign up
- Sign in, sign out
- ~~Google OAuth service~~ Disable
- Find ID, PW

### Description

The member registration feature uses JWT token authentication instead of session authentication. The information in the token is only userId, minimizing the length of the token, and in case the user's token is stolen, the expiration time of the access token is short and the refresh token is long to minimize the use time of the access token.

The membership registration process is as follows.

<img src="https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/111109429/75258dcd-e9d4-4fa8-adad-8004cdb84060"/>

### Code

<details>
    <summary> Service </summary>

    
    @RequiredArgsConstructor
    @Service
    public class UserService {
    
        private final UserRepository userRepository;
        private final TokenProvider tokenProvider;
        private final AuthenticationManagerBuilder authenticationManagerBuilder;
        private final BCryptPasswordEncoder bCryptPasswordEncoder;
        private final RefreshTokenRepository refreshTokenRepository;
        private final MailService mailService;
        private final RefreshTokenService refreshTokenService;
    
        // 회원가입 서비스
        public Long save(AddUserRequest dto) {
            return userRepository.save(User.builder()
                    .userId(dto.getUserId())
                    .email(dto.getEmail())
                    .password(bCryptPasswordEncoder.encode(dto.getPassword()))
                    .build()).getId();
        }
    
        // 아이디 중복 검사
        public boolean checkIdDuplicate(String userId) {
            return userRepository.existsByUserId(userId);
        }
    
        // 로그인 서비스
        public JwtToken login(String userId, String password) {
            // Authentication 객체 생성
            UsernamePasswordAuthenticationToken authenticationToken = new UsernamePasswordAuthenticationToken(userId, password);
            Authentication authentication = authenticationManagerBuilder.getObject().authenticate(authenticationToken);
    
            // 검증된 인증 정보로 JWT 토큰 생성
            JwtToken token = tokenProvider.generateToken(authentication);
    
            // 아이디 기반 사용자 ID 검색
            String userIdInDB = getIdByUserId(userId);
    
            // RefreshToken 객체 생성
            RefreshToken refreshToken = new RefreshToken(userIdInDB, token.getRefreshToken());
    
            // 데이터 베이스에 refreshToken 저장
            refreshTokenRepository.save(refreshToken);
    
            return token;
        }
    
        // 유저의 이메일을 통해 userId 추적
        public String getUserIdByEmail(String email) {
            Optional<User> user = userRepository.findByEmail(email);
            return user.map(User::getUserId).orElse(null);
        }
    
        // 유저의 이메일과 해당 email로 가입된 userId가 있는지, 일치하는지 조회
        public boolean userEmailCheck(String email, String userId) {
            Optional<User> userOptional = userRepository.findByEmail(email);
            return userOptional.map(user -> user.getUserId().equals(userId)).orElse(false);
        }
    
        // 아이디 찾기
        public void findUserId(String email) {
            String userId = getUserIdByEmail(email);
    
            if(userId == null) {
                throw new UsernameNotFoundException("User not found with email" + email);
            }
    
            String content = "아이디는 : " + userId + "입니다.";
            mailService.sendMail(content);
        }
        // 비밀번호 변경
        public boolean changePassword(String userId, String oldPassword, String newPassword) {
            User user = userRepository.findByUserId(userId).orElse(null);
    
            if (user == null) {
                return false;
            }
            if (bCryptPasswordEncoder.matches(oldPassword, user.getPassword())) {
                updatePassword(newPassword, userId);
                return true;
            }
            return false;
        }
        // 비밀번호 업데이트
        public void updatePassword(String newPassword, String userId) {
            User user = userRepository.findByUserId(userId)
                    .orElseThrow(() -> new UsernameNotFoundException("해당 유저의 아이디를 찾을 수 없습니다."));
    
            user.setPassword(bCryptPasswordEncoder.encode(newPassword));
            userRepository.save(user);
        }
    
        // 유저의 아이디를 통해 사용자의 id 추적
        public String getIdByUserId(String userId) {
            Optional<User> user = userRepository.findByUserId(userId);
            return user.map(User::getUserId).orElse(null);
        }
    
        // 로그아웃
        public void logout(String userId) {
            List<RefreshToken> refreshTokens = refreshTokenRepository.findAllByUserId(userId);
    
            if (!refreshTokens.isEmpty()) {
                refreshTokenRepository.deleteAll(refreshTokens);
            }
        }
    }
</details>
    
<details>
    <summary> Controller </summary>
    
    @RequiredArgsConstructor
    @RestController
    @RequestMapping("/members")
    public class MemberController {
    
        private final UserService userService;
        private final MailService mailService;
        private final TokenProvider tokenProvider;
        private final JwtUtilityService jwtUtilityService;
    
        // 회원 가입 기능
        @PostMapping("/signup")
        public ResponseEntity<String> signup(@RequestBody AddUserRequest request) {
            // 아이디 중복 검사 후 진행
            String checkId = request.getUserId();
            boolean isDuplicate = userService.checkIdDuplicate(checkId);
            if (isDuplicate) {
                return ResponseEntity.status(HttpStatus.CONFLICT).body("이미 존재하는 아이디입니다.");
            } else {
                // 회원 정보 DB에 저장
                userService.save(request);
                 return ResponseEntity.ok("회원가입이 완료되었습니다.");
            }
        }
    
        // 로그인 기능
        @PostMapping("/login")
        public ResponseEntity<?> login(@RequestBody AddUserRequest request) {
            String userId = request.getUserId();
            String password = request.getPassword();
            JwtToken token = userService.login(userId, password);
    
            return ResponseEntity.ok(token);
        }
    
        // 로그아웃 기능
        @PostMapping("/logout")
        public ResponseEntity<?> logout(HttpServletRequest request) {
            String userId = jwtUtilityService.getUserIdFromToken(request);
            try{
                userService.logout(userId);
                return ResponseEntity.ok().body("로그아웃 되었습니다.");
            } catch (Exception e) {
                return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("failed");
            }
        }
    
        // 아이디 찾기 기능
        @PostMapping("/findId")
        public ResponseEntity<String> findUserId(@RequestBody MailRequest request) {
            String userId = userService.getUserIdByEmail(request.getEmail());
    
            if(userId != null) {
                mailService.sendUserIdToEmail(request.getEmail(), userId);
                return ResponseEntity.ok("메일이 성공적으로 발송되었습니다.");
            } else {
                return ResponseEntity.status(HttpStatus.NOT_FOUND).body("이메일에 해당하는 아이디가 존재하지 않습니다.");
            }
        }
    
        // 비밀번호 재설정 기능
        @GetMapping("/check/findPw")
        public @ResponseBody Map<String, Boolean> checkEmailId(String email, String userId) {
            Map<String, Boolean> json = new HashMap<>();
            boolean pwFindCheck = userService.userEmailCheck(email, userId);
            json.put("check", pwFindCheck);
            return json;
        }
    
        // 비밀번호 찾기
        @PostMapping("/findPw")
        public ResponseEntity<String> findPassword(@RequestBody MailRequest request) {
            // userEmailCheck 함수에서 해당 이메일과 아이디의 사용자가 있는지 확인합니다.
            boolean exists = userService.userEmailCheck(request.getEmail(), request.getUserId());
    
            if (!exists) {
                // 해당 사용자가 없으면 에러 메시지를 반환합니다.
                return ResponseEntity.badRequest().body("해당 이메일과 아이디로 등록된 사용자가 없습니다.");
            }
    
            // 임시 비밀번호를 생성하고 이메일로 발송합니다.
            String tempPassword = mailService.sendPasswordToEmail(request.getEmail());
    
            // 임시 비밀번호로 사용자의 비밀번호를 업데이트합니다.
            userService.updatePassword(tempPassword, request.getUserId());
    
            return ResponseEntity.ok("임시 비밀번호가 이메일로 발송되었습니다. 로그인 후 비밀번호를 변경해주세요.");
        }
    
    }
</details>

    
<details>
    <summary> Dto </summary>
    
    @Setter
    @Getter
    public class AddUserRequest {
    
        @NotBlank
        @Size(min=2, max = 15, message = "아이디는 2자 이상 15자 이하로 입력해주세요.")
        private String userId;
    
        @NotBlank(message = "이메일 주소를 입력해주세요.")
        @Email(message = "이메일 형식으로 입력해주세요.")
        private String email;
    
        @NotBlank(message = "비밀번호를 입력해주세요.")
        @Size(min = 8, max = 20, message = "비밀번호는 8자 이상 20자 이하로 입력해주세요.")
        private String password;
    }
   

    package com.be.spring.management.dto;
    
    import lombok.Getter;
    import lombok.Setter;
    
    @Getter
    @Setter
    public class MailRequest {
        private String email;
        private String userId;
    }
</details>
    
<details>
    <summary> Entity </summary>
    
    @Table(name = "users")
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @AllArgsConstructor
    @Getter
    @Setter
    @Entity
    @Builder
    public class User implements UserDetails {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        @Column(name = "id", updatable = false)
        private Long id;
    
        @Column(name = "userId", nullable = false, unique = true)
        private String userId;
    
        @Column(name = "email", nullable = false, unique = true)
        private String email;
    
        @Column(name = "password")
        private String password;
    
        @ElementCollection(fetch = FetchType.EAGER)
        @CollectionTable(name = "users_roles", joinColumns = @JoinColumn(name = "user_id"))
        @Column(name = "role")
        @Builder.Default
        private List<String> roles = new ArrayList<>();
    
        @Override
        public Collection<? extends GrantedAuthority> getAuthorities() {
            return this.roles.stream()
                    .map(SimpleGrantedAuthority::new)
                    .collect(Collectors.toList());
        }
    
        @Override // 사용자의 id를 반환(고유 값)
        public String getUsername() {
            return email;
        }
    
        @Override // 사용자의 패스워드 반환
        public String getPassword() {
            return password;
        }
    
        @Override // 계정 만료 여부 반환
        public boolean isAccountNonExpired() {
            return true; // true = 만료되지 않음
        }
    
        @Override // 계정 잠금 여부 반환
        public boolean isAccountNonLocked() {
            return true; // true = 잠금되지 않음
        }
    
        @Override // 패스워드의 만료 여부 반환
        public boolean isCredentialsNonExpired() {
            return true; // true = 만료되지 않음
        }
    
        @Override // 계정 사용 가능 여부 반환
        public boolean isEnabled() {
            return true; // true = 사용 가능
        }
    }
    
    //    // OAuth 서비스
    //    // 사용자 이름
    //    @Column(name = "nickname", unique = true)
    //    private String nickname;
    
    //    @Builder
    //    public User(String email, String password,  role) {
    //        this.email = email;
    //        this.password = password;
    //        this.roles = roles;
    //    }
    //
    //    public void addDevice(Device device) {
    //        devices.add(device);
    //        device.setUser(this);
    //    }
    //
    //    public User update(String nickname) {
    //        this.nickname = nickname;
    //        return this;
    //    }
</details>

    
<details>
    <summary> Repository </summary>
    
    @Repository
    public interface UserRepository extends JpaRepository<User, Long> {
        Optional<User> findByEmail(String email); // email로 사용자 정보 가져오기
        Optional<User> findByUserId(String userId); // userId로 사용자 정보 가져오기
        boolean existsByUserId(String userId); // userId가 이미 존재하는지 확인
    }
</details>

    

---

### ⚙️ Manage Devices

- Add a device
- Get device information
- Change device information

### Description

When device information is received from the user, it is stored in the database along with the macAddress to distinguish the device. Later, data received from communication with the Arduino will be identified by the macAddress as the device in question.

### Code

<details>
    <summary> Service </summary>
    
    @Service
    @RequiredArgsConstructor
    public class DeviceService {
    
        private final DeviceRepository deviceRepository;
        private final UserRepository userRepository;
    
        // 디바이스 추가
        public List<Device> addDevice(String userId, List<String> farmLabels, List<String> macAddresses) {
            
            List<Device> devices = new ArrayList<>();
    
            for (int i = 0; i < farmLabels.size(); i++) {
                Device device = Device.builder()
                        .userId(userId)
                        .farmLabel(farmLabels.get(i))
                        .macAddress(macAddresses.get(i))
                        .build();
                devices.add(device);
            }
    
            return deviceRepository.saveAll(devices);
        }
    
        // 디바이스 가져오기
        public List<DeviceRequest> showDeviceToUser(String userId) {
            List<Device> devices = deviceRepository.findByUserId(userId);
    
            if(devices.isEmpty()) {
                throw new EntityNotFoundException("Device not found for userId: " + userId);
            }
    
            return devices.stream()
                    .map(device -> new DeviceRequest(
                            Collections.singletonList(device.getFarmLabel()),
                            Collections.singletonList(device.getMacAddress())
                    ))
                    .collect(Collectors.toList());
        }
    
        // 디바이스 정보 바꾸기
        public void updateFarmLabel(List<String> macAddresses, List<String> farmLabels) {
            if(macAddresses.size() != farmLabels.size()) {
                throw new RuntimeException("Size of macAddresses and types must be the same.");
            }
    
            for(int j = 0; j < macAddresses.size(); j++) {
                int finalJ = j;
                Device device = deviceRepository.findByMacAddress(macAddresses.get(j))
                        .orElseThrow(() -> new RuntimeException("Device not found with macAddress: " + macAddresses.get(finalJ)));
    
                device.setFarmLabel(farmLabels.get(j));
                deviceRepository.save(device);
            }
        }
    }
</details>
    
<details>
    <summary> Controller </summary>
    
    @RestController
    @RequestMapping("/home")
    @RequiredArgsConstructor
    public class DeviceController {
    
        private final DeviceService deviceService;
        private final TokenProvider tokenProvider;
        private final JwtUtilityService jwtUtilityService;
    
        @GetMapping("/data")
        public ResponseEntity<List<DeviceRequest>> showDevices(HttpServletRequest request) {
            String userId = jwtUtilityService.getUserIdFromToken(request);
            List<DeviceRequest> deviceRequests = deviceService.showDeviceToUser(userId);
            return ResponseEntity.ok(deviceRequests);
        }
    
        @PostMapping("/device")
        public List<Device> addDevices(@RequestBody DeviceRequest deviceRequest, HttpServletRequest request) {
            String userId = jwtUtilityService.getUserIdFromToken(request);
            return deviceService.addDevice(userId, deviceRequest.getFarmLabels(), deviceRequest.getMacAddresses());
        }
    
        @PutMapping("/farmLabel")
        public ResponseEntity<?> updateFarmLabels(@RequestBody DeviceRequest request) {
            deviceService.updateFarmLabel(request.getMacAddresses(), request.getFarmLabels());
            return ResponseEntity.ok().body("Farm labels updated successfully.");
        }
    
    }
    
</details>
    
<details>
    <summary> Dto </summary>    
    
    @Getter
    @Setter
    @AllArgsConstructor
    @NoArgsConstructor
    public class DeviceRequest {
        private List<String> farmLabels;
        private List<String> macAddresses;
    }
    
</details>
    
<details>
    <summary> Entity </summary>    

    @Entity
    @Getter
    @Table(name = "device")
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Setter
    @AllArgsConstructor
    @Builder
    public class Device {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        @Column(name = "deviceId", updatable = false)
        private Long deviceId;
    
        @Column(name = "farmLabel")
        private String farmLabel;
    
        @Column(name = "userId", nullable = false)
        private String userId;
    
        @Column(name = "macAddress", nullable = false, unique = true)
        private String macAddress;
        // 추가 필드 - 디바이스 타입, 모델 번호
    }
</details>
    
<details>
    <summary> Repository </summary>    

    @Repository
    public interface DeviceRepository extends JpaRepository<Device, Long> {
        List<Device> findAllByUserIdAndFarmLabel(String userId, String farmLabel);
    
        Optional<Device> findByMacAddress(String macAddress);    // macAddress를 통해 farmLabel 변경
    
        List<Device> findAllByUserId(String userId);
        List<Device> findByUserId(String userId);
    }
    
</details>
    

---

### 📲 Communicating with Arduino

- Connect using HiveMQ Broker
- Collect data measured by the Arduino
- Save to database and return to client

### Description

The Arduino receives measured data (temperature, light, humidity) and images taken by the camera. The data from the Arduino is stored in the data table, and the images are stored in google cloud storage, and only the URL is stored in the image table.

### Code

<details>
    <summary> Service </summary>
    

    @Service
    @RequiredArgsConstructor
    public class MqttService {
    
        private final DataRepository dataRepository;
        private final ImageRepository imageRepository;
        private final ImageService imageService;
    
        @ServiceActivator(inputChannel = "mqttInputChannel")
        public void handleMessage(Message<?> message) {
            System.out.println("Received MQTT message: " + message.getPayload());
            String topic = (String) message.getHeaders().get("mqtt_receivedTopic");
    
            if ("smartfarm/sensor".equals(topic)) {
                DataDto dataDto = convertToDto((String) message.getPayload());
                DeviceData deviceData = convertSensorDataToEntity(dataDto);
                dataRepository.save(deviceData);
            } else if ("smartfarm/images".equals(topic)) {
                DataDto imageDto = convertImageToDto((String) message.getPayload());
    
                // 이미지를 GCP에 업로드
                String imageName = imageDto.getMacAddress() + "-" + imageDto.getTime() + ".jpg";
                String imageUrl = imageService.uploadImage(imageDto.getImage(), imageName);
                System.out.println("Image uploaded to GCP Storage: " + imageUrl);
    
                // 이미지 URL을 이용해 Entity를 생성
                DeviceImage deviceImage = convertImageDataToEntity(imageDto, imageUrl);
    
                // DB에 저장
                imageRepository.save(deviceImage);
            }
        }
    
        private DataDto convertToDto(String payload) {
            ObjectMapper mapper = new ObjectMapper();
            try {
                return mapper.readValue(payload, DataDto.class);
            } catch (IOException e) {
                throw new RuntimeException("변환에 실패했습니다.", e);
            }
        }
    
        private DeviceData convertSensorDataToEntity(DataDto dto) {
            LocalTime time = LocalTime.parse(dto.getCurrentTime(), DateTimeFormatter.ofPattern("HH:mm:ss"));
            LocalDateTime recordedAt = LocalDateTime.of(LocalDate.now(), time);
    
            return DeviceData.builder()
                    .macAddress(dto.getMacAddress())
                    .temperatureCelsius(dto.getTemperatureCelsius())
                    .humidity(dto.getHumidity())
                    .illuminance(dto.getIlluminance())
                    .recordedAt(recordedAt).build();
        }
    
        private DataDto convertImageToDto(String payload) {
            ObjectMapper mapper = new ObjectMapper();
            try {
                return mapper.readValue(payload, DataDto.class);
            } catch (IOException e) {
                throw new RuntimeException("Image 변환에 실패했습니다.", e);
            }
        }
    
        private DeviceImage convertImageDataToEntity(DataDto imageDto, String imageURL) {
            // 이미지 URL을 사용해서 DeviceImage 엔터티 객체를 생성하고 반환하는 로직
            // 예를 들면:
            DeviceImage deviceImage = new DeviceImage();
            deviceImage.setMacAddress(imageDto.getMacAddress());
            deviceImage.setImageURL(imageURL);
            deviceImage.setTimestamp(imageDto.getTime());
            return deviceImage;
        }
    
        private String generateUniqueImageName(String time) {
            // time을 기반으로 한 유니크한 이미지 파일 이름을 생성
            return time + "_" + UUID.randomUUID().toString() + ".jpg";
        }
    }

    
    @Service
    @RequiredArgsConstructor
    public class DataService {
    
        private final DataRepository dataRepository;
        private final DeviceRepository deviceRepository;
        private final ObjectMapper objectMapper = new ObjectMapper();
    
        public List<Double> getData(String userId, String farmLabel, String type) {
            // userId와 farmLabel을 사용해 macAddress 찾기
            List<Device> devices = deviceRepository.findAllByUserIdAndFarmLabel(userId, farmLabel);
    
            if (devices.isEmpty()) {
                throw new RuntimeException("No devices found for the given userId and farmLabel");
            }
    
            List<DeviceData> dataList = new ArrayList<>();
    
            for (Device device : devices) {
                dataList.addAll(dataRepository.findAllByMacAddress(device.getMacAddress()));
            }
    
            // type 별로 데이터를 추출하여 반환
            return dataList.stream()
                    .map(data -> extractDataByType(data, type))
                    .collect(Collectors.toList());
        }
    
        private Double extractDataByType(DeviceData data, String type) {
            return switch (type) {
                case "temperature" -> data.getTemperatureCelsius();
                case "humidity" -> data.getHumidity();
                case "illuminance" -> data.getIlluminance();
                default -> throw new IllegalArgumentException("Invalid type: " + type);
            };
        }
    
        // 가장 최신 데이터 불러오기
        public List<DeviceData> getLastestData(String userId) {
            List<Device> devices = deviceRepository.findAllByUserId(userId);
    
            List<DeviceData> latestDataList = new ArrayList<>();
            for (Device device : devices) {
                DeviceData latestData = dataRepository.findLatestDataForMacAddress(device.getMacAddress());
                latestDataList.add(latestData);
            }
            return latestDataList;
        }
    }
</details>
    
<details>
    <summary> Controller </summary>
    
    @RestController
    @RequestMapping("/device")
    @RequiredArgsConstructor
    public class DataController {
    
        private final DataService dataService;
        private final JwtUtilityService jwtUtilityService;
    
        @GetMapping("/{type}")
        public ResponseEntity<List<Double>> getSpecificDataByType(
                @RequestParam String farmLabel,
                @PathVariable String type,
                HttpServletRequest request) {
    
            // JWT 토큰에서 userId 추출
            String userId = jwtUtilityService.getUserIdFromToken(request);
    
            List<Double> dataList = dataService.getData(userId, farmLabel, type);
            return ResponseEntity.ok(dataList);
        }
    
        @GetMapping("/lastest")
        public ResponseEntity<List<DeviceData>> getLatestDataForAllDevices(HttpServletRequest request) {
            String userId = jwtUtilityService.getUserIdFromToken(request);
            List<DeviceData> latestDataList = dataService.getLastestData(userId);
            return ResponseEntity.ok(latestDataList);
        }
    
    }
</details>
    
<details>
    <summary> Dto </summary>    
  
    @Getter
    @Setter
    public class DataDto {
    
        // device 데이터를 전달
        private Long deviceId;
        private String macAddress;
        private double humidity;
        private double illuminance;
        private double temperatureCelsius;
        private String currentTime;
    
        // image 전달
        private String image;
        private String time;
    }
    
    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    public class ImageStorageDto {
    
        private MultipartFile image;
    }
</details>
    
<details>
    <summary> Entity </summary>    

    @Entity
    @Getter
    @Setter
    @Builder
    @NoArgsConstructor
    @Table(name = "data")
    @AllArgsConstructor
    public class DeviceData {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        @Column(name = "dataId", updatable = false)
        private Long dataId;
    
        @Column(name = "macAddress", nullable = false)
        private String macAddress;
    
        @Column(name = "temperatureCelsius", nullable = false)
        private Double temperatureCelsius;
    
        @Column(name = "humidity", nullable = false)
        private Double humidity;
    
        @Column(name = "illuminance", nullable = false)
        private Double illuminance;
    
        @Column(name = "recordedAt", nullable = false)
        private LocalDateTime recordedAt;
    }

    
    @Entity
    @Getter
    @Setter
    @AllArgsConstructor
    @Builder
    @Table(name = "image")
    @NoArgsConstructor
    public class DeviceImage {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private Long id;
    
        @Column(name = "timestamp", nullable = false)
        private String timestamp;
    
        @Column(name = "macAddress", nullable = false)
        private String macAddress;
    
        @Column(name = "imageURL")
        private String imageURL;
    }
</details>
    
<details>
<summary> Repository </summary>    
    
    @Repository
    public interface DataRepository extends JpaRepository<DeviceData, Long> {
        List<DeviceData> findAllByMacAddress(String macAddresses);
    
        @Query("SELECT d FROM DeviceData d WHERE d.macAddress = :macAddress AND d.recordedAt = (SELECT MAX(d2.recordedAt) FROM DeviceData d2 WHERE d2.macAddress = :macAddress)")
        DeviceData findLatestDataForMacAddress(String macAddress);
    }
    
    @Repository
    public interface ImageRepository extends JpaRepository<DeviceImage, Long> {
    }
</details>
    
<details>
<summary> Config </summary>    
    
    @Configuration
    public class MqttConfig {
    
        @Value("${mqtt.url}")
        private String mqttServer;
    
        @Value("${mqtt.port}")
        private int mqttPort;
    
        @Value("${mqtt.username}")
        private String mqttUsername;
    
        @Value("${mqtt.password}")
        private String mqttPassword;
    
        @Value("${mqtt.topic}")
        private String mqttTopic;
    
        @Bean
        public MqttConnectOptions mqttConnectOptions() {
            MqttConnectOptions options = new MqttConnectOptions();
            options.setServerURIs(new String[] { "ssl://" + mqttServer + ":" + mqttPort});
            options.setUserName(mqttUsername);
            options.setPassword(mqttPassword.toCharArray());
            return options;
        }
        @Bean
        public MqttPahoClientFactory mqttClientFactory() {
            DefaultMqttPahoClientFactory factory = new DefaultMqttPahoClientFactory();
            factory.setConnectionOptions(mqttConnectOptions());
            return factory;
        }
    
        @Bean
        public MessageChannel mqttInputChannel() {
            return new DirectChannel();
        }
    
        @Bean
        public MessageProducer inbound() {
            MqttPahoMessageDrivenChannelAdapter adapter = new MqttPahoMessageDrivenChannelAdapter(
                    "ssl://" +mqttServer + ":" + mqttPort,
                    MqttClient.generateClientId(), mqttClientFactory(), mqttTopic
            );
            adapter.setCompletionTimeout(5000);
            adapter.setConverter(new DefaultPahoMessageConverter());
            adapter.setQos(0);
            adapter.setOutputChannel(mqttInputChannel());
            return adapter;
        }
    }
</details>
    
<details>
<summary> Google cloud storage </summary>    

    @Service
    @RequiredArgsConstructor
    public class ImageService {
    
        private final Storage storage;
        @Value("${spring.cloud.gcp.storage.bucket}")
        private String bucketName;
    
        public String uploadImage(String base64Image, String imageName) {
            BlobId blobId = BlobId.of(bucketName, imageName);
            BlobInfo blobInfo = BlobInfo.newBuilder(blobId).setContentType("image/jpeg").build();
    
            byte[] bytes = Base64.getDecoder().decode(base64Image);
    
            storage.create(blobInfo, bytes);
    
            return "https://storage.googleapis.com/" + bucketName + "/" + imageName;
        }
    }
</details>
    

---

## 📜 User Manuals

### Producer

- WIFI connection via NFC sticker and enter macAddress per device
- Monitor real-time farm information on a web page

### Consumer

- Check product information by scanning QR code

---