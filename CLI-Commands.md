# SmartPi-GPIO CLI Commands

This page provides a list of all available **SmartPi-GPIO** command-line interface (CLI) commands along with their descriptions and usage examples.

---

## Summary of Commands

| Command | Description | Example |
| --- | --- | --- |
| `gpio version` | Display the version of the SmartPi-GPIO library. | `sudo gpio version` |
| `gpio <pin> mode <in|out>` | Set a GPIO pin as input (`in`) or output (`out`). | `sudo gpio 23 mode in` |
| `gpio <pin> mode <in|out> <pull-up|pull-down|none>` | Configure a pin as input or output with optional pull resistors. | `sudo gpio 23 mode in pull-up` |
| `gpio <pin> write <on|off|high|low|1|0>` | Write a value (`on`, `off`, `1`, `0`) to a GPIO pin. | `sudo gpio 23 write on` |
| `gpio <pin> read` | Read the value of a GPIO pin. | `sudo gpio 23 read` |
| `gpio readall` | Display the state of all GPIO pins. | `sudo gpio readall` |
| `gpio export <pin>` | Export a GPIO pin to make it accessible for operations. | `sudo gpio export 23` |
| `gpio unexport <pin>` | Unexport a GPIO pin to disable further access. | `sudo gpio unexport 23` |
| `gpio pca9685 <channel> <on> <off>` | Set PWM values (`on`, `off`) for a PCA9685 channel. | `sudo gpio pca9685 0 1000 2000` |
| `gpio pca9685 freq <frequency>` | Set the PWM frequency of the PCA9685 module. | `sudo gpio pca9685 freq 60` |

---

## Detailed Command Descriptions

### 1. `gpio version`
- **Description**: Displays the version of the SmartPi-GPIO library.
- **Example**:
   ```bash
   sudo gpio version
   ```

### 2. `gpio <pin> mode <in|out>`
- **Description**: Set a GPIO pin as input or output.
- **Example**:
   ```bash
   sudo gpio 23 mode in
   ```

### 3. `gpio <pin> mode <in|out> <pull-up|pull-down|none>`
- **Description**: Set a GPIO pin as input or output, with optional pull-up or pull-down resistors.
- **Example**:
   ```bash
   sudo gpio 23 mode in pull-up
   ```

### 4. `gpio <pin> write <on|off|high|low|1|0>`
- **Description**: Write a value (`on`, `off`, `1`, or `0`) to a GPIO pin.
- **Example**:
   ```bash
   sudo gpio 23 write on
   ```

### 5. `gpio <pin> read`
- **Description**: Read the value of a GPIO pin.
- **Example**:
   ```bash
   sudo gpio 23 read
   ```

### 6. `gpio readall`
- **Description**: Display the state of all GPIO pins.
- **Example**:
   ```bash
   sudo gpio readall
   ```

### 7. `gpio export <pin>`
- **Description**: Export a GPIO pin to make it accessible for operations.
- **Example**:
   ```bash
   sudo gpio export 23
   ```

### 8. `gpio unexport <pin>`
- **Description**: Unexport a GPIO pin to disable further access.
- **Example**:
   ```bash
   sudo gpio unexport 23
   ```

### 9. `gpio pca9685 <channel> <on> <off>`
- **Description**: Set the PWM values (`on`, `off`) for a specific PCA9685 channel.
- **Example**:
   ```bash
   sudo gpio pca9685 0 1000 2000
   ```

### 10. `gpio pca9685 freq <frequency>`
- **Description**: Set the PWM frequency of the PCA9685 module.
- **Example**:
   ```bash
   sudo gpio pca9685 freq 60
   ```

