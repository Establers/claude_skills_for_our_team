# Common Patterns

## Status Codes + Result Pattern

```c
// status.h
#ifndef STATUS_H
#define STATUS_H

typedef enum {
  STATUS_OK = 0,
  STATUS_INVALID_ARG,
  STATUS_TIMEOUT,
  STATUS_IO_ERROR,
  STATUS_BUSY,
  STATUS_UNSUPPORTED
} status_t;

#endif
```

```c
// Example usage
status_t sensor_read(sensor_t *sensor, uint16_t *out_value) {
  if ((sensor == NULL) || (out_value == NULL)) {
    return STATUS_INVALID_ARG;
  }

  if (!sensor_is_ready(sensor)) {
    return STATUS_BUSY;
  }

  *out_value = sensor_hw_read(sensor->reg_base);
  return STATUS_OK;
}
```

## State Machine Pattern

```c
typedef enum {
  STATE_IDLE = 0,
  STATE_ARMED,
  STATE_RUNNING,
  STATE_ERROR
} app_state_t;

typedef enum {
  EVT_NONE = 0,
  EVT_START,
  EVT_STOP,
  EVT_FAULT
} app_event_t;

static app_state_t app_state = STATE_IDLE;

static void app_handle_event(app_event_t evt) {
  switch (app_state) {
    case STATE_IDLE:
      if (evt == EVT_START) {
        app_state = STATE_ARMED;
      }
      break;
    case STATE_ARMED:
      if (evt == EVT_START) {
        app_state = STATE_RUNNING;
      } else if (evt == EVT_STOP) {
        app_state = STATE_IDLE;
      }
      break;
    case STATE_RUNNING:
      if (evt == EVT_STOP) {
        app_state = STATE_IDLE;
      } else if (evt == EVT_FAULT) {
        app_state = STATE_ERROR;
      }
      break;
    case STATE_ERROR:
      if (evt == EVT_STOP) {
        app_state = STATE_IDLE;
      }
      break;
    default:
      app_state = STATE_ERROR;
      break;
  }
}
```

## Ring Buffer (UART/Logging)

```c
typedef struct {
  uint8_t *buffer;
  size_t size;
  size_t head;
  size_t tail;
} ringbuf_t;

static inline bool ringbuf_is_empty(const ringbuf_t *rb) {
  return rb->head == rb->tail;
}

static inline bool ringbuf_is_full(const ringbuf_t *rb) {
  return ((rb->head + 1U) % rb->size) == rb->tail;
}

bool ringbuf_push(ringbuf_t *rb, uint8_t value) {
  if (ringbuf_is_full(rb)) {
    return false;
  }
  rb->buffer[rb->head] = value;
  rb->head = (rb->head + 1U) % rb->size;
  return true;
}

bool ringbuf_pop(ringbuf_t *rb, uint8_t *out) {
  if (ringbuf_is_empty(rb)) {
    return false;
  }
  *out = rb->buffer[rb->tail];
  rb->tail = (rb->tail + 1U) % rb->size;
  return true;
}
```

## ISR-to-Main Loop Deferral

```c
// ISR: minimal work, push to ring buffer and set flag
volatile bool uart_rx_pending = false;

void UART_IRQHandler(void) {
  uint8_t byte = uart_read_byte();
  ringbuf_push(&uart_rx_rb, byte);
  uart_rx_pending = true;
}

// Main loop: heavier processing
void app_main_loop(void) {
  if (uart_rx_pending) {
    uart_rx_pending = false;
    uint8_t byte;
    while (ringbuf_pop(&uart_rx_rb, &byte)) {
      uart_process_byte(byte);
    }
  }
}
```

## Driver/HAL Layering

```c
// hal_gpio.h
typedef struct {
  void (*write)(uint32_t pin, bool level);
  bool (*read)(uint32_t pin);
} hal_gpio_t;

// app uses HAL, not registers directly
void led_set(const hal_gpio_t *gpio, uint32_t pin, bool on) {
  gpio->write(pin, on);
}
```

## Skeleton Projects

When starting new firmware work:
1. Start from vendor SDK examples (Renesas FSP) and bring-up minimal bare-metal template
2. Prefer reference boards that match target MCU family
3. Validate clocking, linker script, and startup code first
4. Add BSP and HAL layers before application logic
5. Bring up peripherals one at a time with loopback tests
