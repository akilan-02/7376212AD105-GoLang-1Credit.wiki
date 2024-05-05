_**CODE FOR TO RUN IN LOCALHOST:**_
```
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "AKILAN")
	})
	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212AD105")
	})
	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "ARTIFICIAL INTELLIGENCE AND DATA SCIENCE")
	})
	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "BLACK")
	})
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
```

_**OUTPUT:**_

![LOCALHOST](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/87dbed08-eaec-4a68-a705-b9b0378b573a)

_**DOCKER COMMAND'S :**_

![DOCKER COMMAND 1](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/cd1166fd-3b1b-4fc1-9b63-0928ce7c3d4b)
![DOCKER COMMAND 2](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/6390d3a7-8e6c-48c9-b816-17458ce0792d)

 _**OUTPUT :**_

![DOCKER OUTPUT](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/e699e010-108d-4a02-8045-5de6f176483e)

_**DOCKER COMMEND:**_

![DOCKER COMMAND 3](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/afb3deb2-9acf-4b93-91f4-e7dd60d6f3e3)

_**OUTPUT:**_

![DOCKER OUTPUT 3](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/1d6dbd63-f89b-4779-979e-5622f8961e0b)

_**DOCKER IMAGES:**_
![D IMAGES](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/c0604983-9761-4eb4-a0d6-4460e9d71ca0)
_**2:**_
![image](https://github.com/akilan-02/Reg-Num-GoLang-1Credit/assets/118260365/7f388ecd-6487-498d-91f8-6f453b0ca035)
![image](https://github.com/akilan-02/7376212AD105-GoLang-1Credit/assets/118260365/82c4cacf-58bf-41b6-9e14-ab963e15f8e4)

