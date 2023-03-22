# UseCustomForm

``Ga usah pake step 1 dan 2 karena belum ku publish di npm -Rhesa Slay- ``

##  1. Initialisasi

```yarn add use-custom-form```

## 2. Import useCustomForm

```import useCustomForm from 'use-custom-form';```

## 3. Buat initialValues yang akan digunakan pada form.

```
const initialValues = {
  username: '',
  password: '',
};
```

## 4. Buat Validation Schema

```
const validationSchema = {
  username: (value: string) => {
    if (!value) {
      return 'Username is required';
    }
    return undefined;
  },
  password: (value: string) => {
    if (!value) {
      return 'Password is required';
    }
    return undefined;
  },
};
```

## 5. Buat onSubmit function untuk menghandle ketika form di submit.

```
const onSubmit = async (formValues: FormValues) => {
  // implement your form submission logic here
  console.log(formValues);
};
```

## 6. Panggil useCustomForm dan berikan props yang diperlukan.

```
const { handleSubmit, handleChange, values, errors, isSubmitting, resetForm } =
  useCustomForm({
    initialValues,
    onSubmit,
    validationSchema,
  });
```

## 7. Implementasikan ke dalam komponen.
```
<form onSubmit={handleSubmit}>
  <div>
    <label>
      Username:
      <input type="text" name="username" value={values.username} onChange={handleChange} />
    </label>
    {errors.username && <div>{errors.username}</div>}
  </div>
  <div>
    <label>
      Password:
      <input type="password" name="password" value={values.password} onChange={handleChange} />
    </label>
    {errors.password && <div>{errors.password}</div>}
  </div>
  <button type="submit" disabled={isSubmitting}>
    Submit
  </button>
  <button type="button" onClick={resetForm}>
    Reset
  </button>
</form>
```


***



## **Contoh Penggunaan initialValues**

initialValues digunakan untuk memberikan nilai awal pada form fields.

Misalnya, untuk memberikan nilai awal pada field username dan password, dapat dituliskan seperti berikut:
```
const initialValues = {
  username: 'john_doe',
  password: '',
};
```
Nilai awal untuk field username adalah john_doe, sementara nilai awal untuk field password adalah kosong ('').

Contoh penggunaan initialValues:
```
import React from "react";
import useCustomForm from "./useCustomForm";

const initialValues = {
  username: "",
  password: "",
};

const validationSchema = {
  username: (value: string) => {
    if (!value) {
      return "Username is required";
    }
    return undefined;
  },
  password: (value: string) => {
    if (!value) {
      return "Password is required";
    }
    return undefined;
  },
};

const LoginForm = () => {
  const onSubmit = async (values: any) => {
    // Logic to handle form submission
  };

  const { values, errors, handleChange, handleSubmit, isSubmitting } = useCustomForm({
    initialValues,
    onSubmit,
    validationSchema,
  });

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Username:</label>
        <input type="text" name="username" value={values.username} onChange={handleChange} />
        {errors.username && <div>{errors.username}</div>}
      </div>
      <div>
        <label>Password:</label>
        <input type="password" name="password" value={values.password} onChange={handleChange} />
        {errors.password && <div>{errors.password}</div>}
      </div>
      <button type="submit" disabled={isSubmitting}>
        Submit
      </button>
    </form>
  );
};

export default LoginForm;
```

Dalam contoh ini, kita membuat sebuah form login sederhana menggunakan custom hook useCustomForm. Kita mengatur nilai awal dari initialValues menjadi objek kosong dengan dua properti, username dan password.

Kita juga mendefinisikan sebuah validationSchema untuk memvalidasi nilai dari setiap field form. Dalam contoh ini, kita menambahkan validasi sederhana untuk memastikan bahwa kedua field tidak kosong.

Kemudian, kita memanggil useCustomForm dalam component LoginForm, dan menyediakan initialValues, onSubmit, dan validationSchema sebagai props. Kita juga mengekstrak nilai-nilai yang diberikan kembali oleh custom hook tersebut, seperti values, errors, handleChange, handleSubmit, dan isSubmitting.

Kita menggunakan nilai-nilai ini untuk mengatur nilai input field dan memvalidasi form saat di-submit. Saat kita menekan tombol submit, kita akan memanggil fungsi onSubmit yang kita berikan pada props useCustomForm, dan mengirimkan nilai dari semua field form.