# UseCustomForm

##  1. Initialisasi

```yarn add use-custom-form```

## 2. Import useCustomForm

```import useCustomForm from 'use-custom-form';```

## 3. Buat initialValues yang akan digunakan pada form.

```const initialValues = {
  username: '',
  password: '',
};
```

## 4. Buat Validation Schema

```const validationSchema = {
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


