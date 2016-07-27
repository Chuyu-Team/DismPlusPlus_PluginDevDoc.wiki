该函数类似DllGetClassObject；开发者通过实现这个函数来在工具箱增加功能；插件对传入的命令行的解析等功能

### 定义示例
```
HRESULT WINAPI DismCreateInstance2(
	_In_ DismSession Session,
	_In_ const GUID& InstanceIID,
	_Out_ void** ppInstance
);
```

### 参数释义

#### DismSession Session
映像会话，可以使用此获取映像的各种信息（可以看作映像会话的句柄）

#### GUID& InstanceIID
接口的GUID

#### void** ppInstance
根据接口的GUID返回的接口示例

### 返回值
如果函数执行成功，请返回 S_OK，其他任何值都表示错误

### 注意
该函数需要导出为符号