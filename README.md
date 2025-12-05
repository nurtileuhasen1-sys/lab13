# lab13
import java.util.Objects;

// 1. ИНТЕРФЕЙС СОСТОЯНИЯ
public interface RequestState {
    void sendToClient(BookingRequest request);
    void paymentReceived(BookingRequest request);
    void paymentFailed(BookingRequest request);
    void confirmBooking(BookingRequest request);
    void cancel(BookingRequest request);
    void printStatus();
}

// 2. КЛАСС КОНТЕКСТА
public class BookingRequest {
    private RequestState currentState;
    private final String requestId;

    // Инициализация всех возможных состояний
    private final RequestState createdState = new CreatedState();
    private final RequestState waitingForPaymentState = new WaitingForPaymentState();
    private final RequestState paidState = new PaidState();
    private final RequestState confirmedState = new ConfirmedState();
    private final RequestState cancelledState = new CancelledState();

    public BookingRequest(String requestId) {
        this.requestId = requestId;
        this.currentState = createdState; // Начальное состояние: Создана [cite: 37]
        System.out.println("Заявка " + requestId + " создана.");
        this.currentState.printStatus();
    }

    public void setState(RequestState newState) {
        this.currentState = newState;
        System.out.println("-> Заявка " + requestId + " изменила состояние.");
        this.currentState.printStatus();
    }

    // Методы, делегирующие действия текущему состоянию
    public void sendToClient() { currentState.sendToClient(this); }
    public void paymentReceived() { currentState.paymentReceived(this); }
    public void paymentFailed() { currentState.paymentFailed(this); }
    public void confirmBooking() { currentState.confirmBooking(this); }
    public void cancel() { currentState.cancel(this); }

    // Геттеры состояний
    public RequestState getCreatedState() { return createdState; }
    public RequestState getWaitingForPaymentState() { return waitingForPaymentState; }
    public RequestState getPaidState() { return paidState; }
    public RequestState getConfirmedState() { return confirmedState; }
    public RequestState getCancelledState() { return cancelledState; }
}

// 3. КЛАССЫ КОНКРЕТНЫХ СОСТОЯНИЙ

class CreatedState implements RequestState {
    @Override
    public void sendToClient(BookingRequest request) {
        // Правило: Создана -> Ожидает оплаты [cite: 43]
        System.out.println("Отправка заявки клиенту. Установка срока оплаты.");
        request.setState(request.getWaitingForPaymentState());
    }

    @Override
    public void paymentReceived(BookingRequest request) {
        System.out.println("Ошибка: Заявка еще не отправлена клиенту для оплаты.");
    }
    
    @Override
    public void paymentFailed(BookingRequest request) {
        System.out.println("Ошибка: Оплата не может провалиться в состоянии 'Создана'.");
    }

    @Override
    public void confirmBooking(BookingRequest request) {
        System.out.println("Ошибка: Сначала требуется оплата.");
    }

    @Override
    public void cancel(BookingRequest request) {
        System.out.println("Отмена заявки в начальном состоянии.");
        request.setState(request.getCancelledState());
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Создана] Ожидает отправки клиенту.");
    }
}

class WaitingForPaymentState implements RequestState {
    @Override
    public void sendToClient(BookingRequest request) {
        System.out.println("Ошибка: Заявка уже ожидает оплаты.");
    }

    @Override
    public void paymentReceived(BookingRequest request) {
        // Правило: Ожидает оплаты -> Оплачена [cite: 45]
        System.out.println("Клиент произвел оплату. Переход к проверке бронирования.");
        request.setState(request.getPaidState());
    }
    
    @Override
    public void paymentFailed(BookingRequest request) {
        // Правило: Ожидает оплаты -> Отменена [cite: 46]
        System.out.println("Истек срок оплаты. Заявка отменяется.");
        request.setState(request.getCancelledState());
    }

    @Override
    public void confirmBooking(BookingRequest request) {
        System.out.println("Ошибка: Сначала должна быть произведена оплата.");
    }

    @Override
    public void cancel(BookingRequest request) {
        System.out.println("Заявка отменена клиентом.");
        request.setState(request.getCancelledState());
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Ожидает оплаты] Ждем оплаты от клиента.");
    }
}

class PaidState implements RequestState {
    @Override
    public void sendToClient(BookingRequest request) {
        System.out.println("Ошибка: Заявка уже оплачена.");
    }

    @Override
    public void paymentReceived(BookingRequest request) {
        System.out.println("Ошибка: Заявка уже оплачена.");
    }
    
    @Override
    public void paymentFailed(BookingRequest request) {
        System.out.println("Ошибка: Оплата уже прошла. Нельзя провалить оплату.");
    }

    @Override
    public void confirmBooking(BookingRequest request) {
        // Правило: Оплачена -> Подтверждена [cite: 47]
        System.out.println("Проверка бронирования завершена. Бронирование успешно подтверждено.");
        request.setState(request.getConfirmedState());
    }

    @Override
    public void cancel(BookingRequest request) {
        System.out.println("Отмена оплаченной заявки (требуется возврат средств).");
        request.setState(request.getCancelledState());
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Оплачена] Ожидает окончательного подтверждения бронирования.");
    }
}

class ConfirmedState implements RequestState {
    @Override
    public void sendToClient(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка уже подтверждена.");
    }

    @Override
    public void paymentReceived(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка уже подтверждена.");
    }
    
    @Override
    public void paymentFailed(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка уже подтверждена.");
    }

    @Override
    public void confirmBooking(BookingRequest request) {
        System.out.println("Действие невозможно: Бронирование уже подтверждено.");
    }

    @Override
    public void cancel(BookingRequest request) {
        System.out.println("Отмена подтвержденной заявки (требуется сложный процесс).");
        request.setState(request.getCancelledState());
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Подтверждена] Бронирование успешно завершено.");
    }
}

class CancelledState implements RequestState {
    // Правило: Отменена - это финальное состояние [cite: 48]
    @Override
    public void sendToClient(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка отменена.");
    }

    @Override
    public void paymentReceived(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка отменена.");
    }
    
    @Override
    public void paymentFailed(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка отменена.");
    }

    @Override
    public void confirmBooking(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка отменена.");
    }

    @Override
    public void cancel(BookingRequest request) {
        System.out.println("Действие невозможно: Заявка уже отменена.");
    }

    @Override
    public void printStatus() {
        System.out.println("[Состояние: Отменена] Заявка закрыта.");
    }
}

// 4. КЛАСС ДЛЯ ДЕМОНСТРАЦИИ (MAIN)
public class Main {
    public static void main(String[] args) {
        
        System.out.println("\n--- СЦЕНАРИЙ 1: УСПЕШНОЕ БРОНИРОВАНИЕ ---");
        BookingRequest request1 = new BookingRequest("B-1001");
        
        request1.sendToClient();      // Создана -> Ожидает оплаты
        request1.paymentReceived();   // Ожидает оплаты -> Оплачена
        request1.confirmBooking();    // Оплачена -> Подтверждена
        
        System.out.println("\n--- Проверка невалидных действий (Подтвержденная) ---");
        request1.paymentReceived(); 
        request1.sendToClient();
        
        System.out.println("\n--- СЦЕНАРИЙ 2: Оплата не поступила вовремя ---");
        BookingRequest request2 = new BookingRequest("B-1002");
        
        request2.sendToClient();      // Создана -> Ожидает оплаты
        request2.paymentFailed();     // Ожидает оплаты -> Отменена
        
        System.out.println("\n--- Проверка невалидных действий (Отмененная) ---");
        request2.paymentReceived();
        request2.confirmBooking();

        System.out.println("\n--- СЦЕНАРИЙ 3: Отмена клиентом на этапе ожидания оплаты ---");
        BookingRequest request3 = new BookingRequest("B-1003");
        
        request3.sendToClient();      // Создана -> Ожидает оплаты
        request3.cancel();            // Ожидает оплаты -> Отменена

        System.out.println("\n--- СЦЕНАРИЙ 4: Отмена до отправки клиенту ---");
        BookingRequest request4 = new BookingRequest("B-1004");
        request4.cancel();            // Создана -> Отменена
    }
}
