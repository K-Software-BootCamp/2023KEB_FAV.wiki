# Front End

## Purpose
It receives data from the server, sorts and processes the data according to the user's choices, and displays it to the user. It also creates a static web for consumers to view, thus eliminating the information imbalance between consumers and producers.

## Technical Stack
- Language: JavaScript
- Library: React
- Bundling Tool: [Vite](https://vitejs.dev/) 
- Package Manager: [npm](https://github.com/npm/cli)
- Compiler: [SWC](https://github.com/swc-project/swc)
- <details>   <summary>
      React Library
    </summary>

    <ul>
      <li>Technical</li>
      <ul>
        <li>Global State Management: <a href="https://www.npmjs.com/package/zustand">zustand</a> </li>
        <li>Asynchronous HTTP Network: <a href="https://www.npmjs.com/package/axios">axios</a> </li>
        <li>Network Testing:<a href="https://www.npmjs.com/package/axios-mock-adapter">axios-mock-adapter</a></li>
        <li>Date #1:<a href="https://www.npmjs.com/package/dayjs">dayjs</a></li>
        <li>Date #2:<a href="https://www.npmjs.com/package/moment">moment</a></li>
        <li>Routing:<a href="https://www.npmjs.com/package/react-router-dom">react-router-dom</a></li>
      </ul>
      <li>Styling</li>
      <ul>
        <li>CSS Library: <a href="https://www.npmjs.com/package/tailwindcss">tailwindcss</a> </li>
        <li>UI Library: <a href="https://www.npmjs.com/package/@mui">MUI</a> </li>
        <li>CSS Preprocessors: <a href="https://www.npmjs.com/package/postcss">postcss</a> </li>
        <li>CSS Prefixer: <a href="https://www.npmjs.com/package/autoprefixer">autoprefixer</a> </li>
        <li>Chart Library: <a href="https://www.npmjs.com/package/@nivo">nivo.rocks</a> </li>
      </ul>
    </ul>
  </details>

## feature

### Network Handle, Axios Interceptor
JWT authentication is used to secure information traveling over the network.
We used access tokens and refresh tokens, and we use the Axios interceptor to communicate with the server by putting tokens in the header of every request.
If the server notifies you that your access token has expired,it will automatically request a refresh token, reissue the access token, and resend the previous reques

<details>
  <summary>
    Axios Interceptor, request handle
  </summary>

  ```javaScript
  const AxiosApi = axios.create({
    baseURL: baseUrl,
    headers: { 'Content-Type': 'application/json' }
  });

  AxiosApi.interceptors.request.use(
    config  => {
      const accessToken = getCookie('accessToken');
      console.log('axios interceptor, accessToken', accessToken)
      const refreshToken = getCookie('refreshToken');
      console.log('axios interceptor, refreshToken', refreshToken)
      if (!accessToken || !refreshToken) {
        config.headers.accessToken = null;
        config.headers.refreshToken = null;
        return config;
      }

      if (config.headers && accessToken && refreshToken ) {
        config.headers.authorization = `Bearer ${accessToken}`;
        config.headers.Accept = "*/*, application/json, text/plain";
        return config;
      }
      
      console.log('request start', config)
    },
    error  => {
      console.log("request error", error);
      return Promise.reject(error);
    }
  );
  ```
</details>

<details>
  <summary>
    Axios Interceptor, response handle
  </summary>

  ```javaScript
  const AxiosApi = axios.create({
    baseURL: baseUrl,
    headers: { 'Content-Type': 'application/json' }
  });

  AxiosApi.interceptors.response.use(
    response => {
      console.log("get response", response);
      return response
    },
    async (error) => {
      const originalRequest = error.config; 
      const refreshToken = await getCookie('refreshToken')
      const { data } = await axios.post(refreshRequestUrl, {}, {
        headers: { authorization: `Bearer ${refreshToken}` }
      });
      const [newAccessToken, newRefreshToken ] = data
      setCookie('accessToken', newAccessToken);
      setCookie('refreshToken', newRefreshToken);
      originalRequest.headers.authorization = `Bearer ${newAccessToken}`;
      return axios(originalRequest)
    },
    error => {
      console.log(error)
      return Promise.reject(error)
    }
  );
  ```
</details>


### Manage Members

<details>
  <summary>
    Login
  </summary>

  ```javaScript
    const inputValidation = () => {
      userId.length >= 4 && userEmail.includes('@') && userPassword.length >= 5
        ? setButton(false) : setButton(true)
    }
    const handleSubmit = async ({ userId, userEmail, userPassword }) => {
      const response = await requestSignUp({ userId, userEmail, userPassword });
      response?.status === 200
        ? redirection()
        : alert(errorMessage)
    };
    const requestSignUp = async ({ userId, userPassword, userEmail }) => {
    try
    {
      const response = await axios.post(`${baseUrl}/members/signup`, {
        userId: userId,
        email: userEmail,
        password: userPassword,
      });
      console.log(response)
      return response;
    }
    catch (error)
    {
      console.log(error);
      return error;
    }
  }
  ```
    </details>

<details>
  <summary>LogIn Screen Shot</summary>

  <img width="1120" alt="스크린샷 2023-08-22 190402" src="https://github.com/K-Software-BootCamp/2023KEB_FAV/assets/139527412/d100703d-8016-4af6-a3ea-31c318c5bc40">

  </details>


<details>
  <summary>
    Sign up
  </summary>

  ```javaScript
    const inputValidation = () => {
      userId.length >= 4 && userEmail.includes('@') && userPassword.length >= 5
        ? setButton(false) : setButton(true)
    }

    const handleSubmit = async ({ userId, userEmail, userPassword }) => {
      const response = await requestSignUp({ userId, userEmail, userPassword });
      response?.status === 200
        ? redirection()
        : alert(errorMessage)
    };

    const requestSignUp = async ({ userId, userPassword, userEmail }) => {
    try
    {
      const response = await axios.post(`${baseUrl}/members/signup`, {
        userId: userId,
        email: userEmail,
        password: userPassword,
      });
      console.log(response)
      return response;
    }
    catch (error)
    {
      console.log(error);
      return error;
    }
  }
  ```
</details>

<details>
  <summary>Sign Up Screen Shot</summary>

<img width="1120" alt="스크린샷 2023-08-22 190405" src="https://github.com/K-Software-BootCamp/2023KEB_FAV/assets/139527412/bd92cbc0-d342-4c07-97d2-87570bd97976">

</details>


<details>
  <summary>
    Log Out
  </summary>

  ```javaScript
    async function logOut() {
      try {
        const response = await AxiosApi.post('/members/logout');
        console.log('response', response)
        removeCookie('accessToken'),
        removeCookie('refreshToken')
      } catch (error) {
        console.error(error);
        alert(errorMsg)
      }
    }
  ```
</details>

<details>
  <summary>
    Find Password
  </summary>

  ```javaScript
    async function findPassword({userEmail, userId}) { 
      try {
        const response = await AxiosApi.post('/members/findPw', {
          'email': userEmail,
          'userId': userId
        });
        console.log('response', response)
      } catch (error) {
        error.status === 500
          ? console.log(error.status)
          : {}
        console.error(error);
      }
    }
  ```
</details>

<details>
  <summary>
    Find ID
  </summary>

  ```javaScript
    async function findId({userEmail}) { 
      try {
        const response = await AxiosApi.post('/members/findId', {
          'email': userEmail
        });
        console.log('response', response)
      } catch (error) {
        error.status === 500
          ? console.log(error.status)
          : {}
        console.error(error);
      }
    }
  ```
</details>

<details>
  <summary>
    Change Password
  </summary>

  ```javaScript
    async function changePassword({oldPassword, newPassword}) { 
      try {
        const response = await AxiosApi.get('/members/check/findPw', {
          "oldPassword" : oldPassword,
          "newPassword" : newPassword
        });
        console.log('response', response)
      } catch (error) {
        error.status === 500
          ? console.log(error.status)
          : {}
        console.error(error);
      }
    }
  ```
</details>


### Get Data
After logging in, all requests are made with the issued token. First, we get the mac addresses and "farm" values of all the user's devices and store them in a state.
After that, it gets the MAC addresses and values of all devices registered to the user and stores them in a state.
Then, when the user selects a farm, it selects the breweries that are included in the farm and filters the values of those beers again to show them as the data of the farm.

<details>
  <summary>
    Get Farm and Mac Address
  </summary>

  ```javaScript
    async function fetchDeviceData() { 
      try{
        const response = await AxiosApi.get('/home/data', );
        const farmSet = new Set(response.data.farmLabels)
        setFarmList([...farmSet])
        setDeviceData(response.data)
      } catch (error) {
        error.status === 500
          ? console.log(error.status)
          : {}
        console.error(error);
      }
    }
  ```
</details>

<details>
  <summary>
    Get Every Data belong to User
  </summary>

  ```javaScript
    async function fetchLatestData() { 
      try {
        const response = await AxiosApi.get('/device/lastest', );
        setFarmData(processData(response.data))
      } catch (error) {
        error.status === 500
          ? console.log(error.status)
          : {}
        console.error(error);
      }
    }
  ```
</details>


### Show Data
An open source library called nivo.rock processes the data it receives and displays it to the user.
<details>
  <summary>
  Process Data
  </summary>

  ```javaScript
    function processData(array) {
      const result = {};
      array.forEach(object => {
        const { dataId, macAddress, temperatureCelsius, humidity, illuminance, recordedAt } = object;
        result[macAddress] = {
          temperatureCelsius,
          humidity,
          illuminance,
          recordedAt
        };
      });
      return result;
    }
  ```
</details>

### Manage Devices
Provides the ability to add a device or change a device's farm affiliation.
<details>
  <summary>
  Add Device
  </summary>

  ```javaScript
  export default function AddDevice() {

  const [input, setInput] = useState("");
  const [addDeviceList, setList] = useState([]);

  const handleSubmit = (e) => {
    e.preventDefault();
    if (input.trim() !== "") {
      setList([...addDeviceList, input.trim()]);
      setInput("");
    }
  };
  const handleSendData = async () => {
    try {
      const response = await axios.post(POST_API, {
        data: addDeviceList,
      });
    } catch (error) {
      console.error( error);
    }
  };
  ```
</details>

<details>
  <summary>
  Change Devices Farm
  </summary>

  ```javaScript
    function handleCheckboxClick(mac_address) {
      setSelected((prevSelected) =>
        prevSelected.includes(mac_address)
          ? prevSelected.filter((item) => item !== mac_address)
          : [...prevSelected, mac_address]
      );
    }

    function handleFarmChange(newFarm) {
      setSelected((prevSelected) => {
        const updatedData = prevSelected.map((mac_address) => ({
          mac_address,
          farm: newFarm,
        }));

        setEditedData((prevEditedData) => {
          const filteredData = prevEditedData.filter(
            (item) => !prevSelected.includes(item.mac_address)
          );
          return [...filteredData, ...updatedData];
        });
        return [];
      });
    }
    function handleAddFarm() {
      setFarms((prevFarms) => [...prevFarms, newFarmName]);
      setNewFarmName('');
      setShowModal(false);
    }

    async function handleSubmit() {
      try {
        await axios.put(DATA_API, editedData);
        setData((prevData) =>
          prevData.map((item) => {
            const updatedItem = editedData.find(
              (edit) => edit.mac_address === item.mac_address
            );
            return updatedItem ? updatedItem : item;
          })
        );
        setEditedData([]);
      } catch (error) {
        console.error(error);
      }
    }
  ```
</details>

### Producer Web
This may not be a lot of data technically, but it's enough to cause cognitive overload. To avoid this, the data has been processed and displayed by layering and filtering to keep the cognitive load within reasonable bounds.

<details>
  <summary>Screen Shot</summary>

<img width="1107" alt="스크린샷 2023-08-22 191735" src="https://github.com/K-Software-BootCamp/2023KEB_FAV/assets/139527412/e56a2eac-4581-4c01-9064-e19ede819da9">
<img width="1120" alt="스크린샷 2023-08-23 102139" src="https://github.com/K-Software-BootCamp/2023KEB_FAV/assets/139527412/a541789d-c63c-4fda-9355-e44bc379d0bf">
<img width="1120" alt="스크린샷 2023-08-23 102035" src="https://github.com/K-Software-BootCamp/2023KEB_FAV/assets/139527412/a297b5b4-8aa1-4c58-9e48-7904ff188ffc">


</details>



### Clinet Web
To create a corrected site for consumers to view, the URL was assigned using an edge computing service and converted to a QR code for easy retrieval with a smartphone.
<details>
  <summary>QR Code</summary>

<img width="194" alt="qrCode" src="https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/ec584e7f-776d-4894-9511-bf5524f9790e">

</details>

<details>
  <summary>Screen Shot</summary>

![KakaoTalk_20230822_182038928_05](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/dda6c52c-f98e-44d4-b998-ee2ef1e4fcc3)
![KakaoTalk_20230822_182038928](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/b12d5d10-e21b-42e2-a24d-cab300d931a3)
![KakaoTalk_20230822_182038928_01](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/a04ecea7-d1fe-4744-9535-157ba107b37f)
![KakaoTalk_20230822_182038928_02](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/d57777cf-8064-401b-867f-094f57679aed)
![KakaoTalk_20230822_182038928_03](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/21765299-c3e7-47d7-8b83-2a84aadb5cdf)
![KakaoTalk_20230822_182038928_04](https://github.com/jadewisemann/Smart_Farm_Monitoring_System/assets/139527412/5112f822-945e-42af-95ee-4c73e84cb32b)


</details>

