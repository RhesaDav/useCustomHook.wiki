# Dokumentasi ModalProvider dan useModal

## Pengantar
Dokumentasi ini menjelaskan cara menggunakan ModalProvider dan useModal dalam pengembangan aplikasi React.

## ModalProvider
ModalProvider adalah komponen yang bertanggung jawab untuk menyediakan konteks (context) untuk modal yang akan ditampilkan dalam aplikasi.

## Properti
ModalProvider tidak memiliki properti.

## Contoh Penggunaan
```
import { ModalProvider } from "./ModalProvider";

function App() {
  return (
    <ModalProvider>
      <AppContent />
    </ModalProvider>
  );
}
```

## useModal
useModal adalah hook (kait) yang menyediakan akses ke konteks modal yang disediakan oleh ModalProvider.

## Properti
useModal tidak memiliki properti.

## Contoh Penggunaan
```
import { useModal } from "./ModalProvider";

function MyComponent() {
  const { isOpen, openModal, closeModal } = useModal();

  const handleOpenModal = () => {
    openModal("my-modal", <MyModalContent />);
  };

  const handleCloseModal = () => {
    closeModal();
  };

  return (
    <div>
      <button onClick={handleOpenModal}>Buka Modal</button>
      {isOpen && (
        <div>
          <MyModal onClose={handleCloseModal} />
        </div>
      )}
    </div>
  );
}
```

## Contoh Penggunaan Dua Modal
```
import { ModalProvider, useModal } from "./ModalProvider";

function App() {
  return (
    <ModalProvider>
      <ModalOneButton />
      <ModalTwoButtons />
    </ModalProvider>
  );
}

function ModalOneButton() {
  const { isOpen, openModal, closeModal } = useModal();

  const handleOpenModal = () => {
    openModal("modal-one-button", <ModalOneButtonContent />);
  };

  const handleCloseModal = () => {
    closeModal();
  };

  return (
    <div>
      <button onClick={handleOpenModal}>Buka Modal 1</button>
      {isOpen && (
        <div>
          <Modal onClose={handleCloseModal} />
        </div>
      )}
    </div>
  );
}

function ModalTwoButtons() {
  const { isOpen, openModal, closeModal } = useModal();

  const handleOpenModal = () => {
    openModal("modal-two-buttons", <ModalTwoButtonsContent />);
  };

  const handleCloseModal = () => {
    closeModal();
  };

  return (
    <div>
      <button onClick={handleOpenModal}>Buka Modal 2</button>
      {isOpen && (
        <div>
          <Modal onClose={handleCloseModal} />
        </div>
      )}
    </div>
  );
}
```

## Kesimpulan
ModalProvider dan useModal adalah dua komponen yang sangat berguna dalam pengembangan aplikasi React yang membutuhkan tampilan modal. Dengan menggunakan ModalProvider dan useModal, kita dapat dengan mudah menampilkan dan menutup modal dengan sedikit usaha dan kode.