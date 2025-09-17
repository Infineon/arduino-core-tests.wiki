## XMC-for-Arduino Coverage

In this table you find an overview of the Arduino cores the tests are currently running on.
- :white_check_mark: indicates the test is supported on the platform.
- :question: indicates that the support needs to be verified.
- :x: indicates the test needs to be implemented on the platform or modified to run on the platform.
- :no_entry_sign: indicates the test is not relevant for the platform.

| Test                           |   XMC3.x-XMC14002go |    XMC3.x-XMC4700    |   XMC4.x-XMC14002go  |    XMC4.x-XMC4700    |
|--------------------------------|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
| analogio_adc                   | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| analogio_dac                   |   :no_entry_sign:    | :white_check_mark:   |   :no_entry_sign:    | :white_check_mark:   |
| analogio_pwm                   |         :x:          | :white_check_mark:   |     :question:       | :white_check_mark:   |
| can_connected2_node1           | :white_check_mark:   |     :question:       |     :question:       |   :no_entry_sign:    |
| can_connected2_node2           | :white_check_mark:   |         :x:          |     :question:       |   :no_entry_sign:    |
| can_single                     |         :x:          |         :x:          |     :question:       |   :no_entry_sign:    |
| digitalio_single               | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| interrupts_single              |         :x:          | :white_check_mark:   |     :question:       | :white_check_mark:   |
| pulse_board1                   | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| pulse_board2                   | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| random                         | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| spi_connected1_loopback        |         :x:          |         :x:          |     :question:       |   :no_entry_sign:    |
| spi_connected2_masterpingpong  |         :x:          |         :x:          |     :question:       | :white_check_mark:   |
| spi_connected2_slavepingpong   |         :x:          |         :x:          |     :question:       | :white_check_mark:   |
| time_single                    |         :x:          |         :x:          |     :question:       | :white_check_mark:   |
| tone_no_tone                   |         :x:          |         :x:          |     :question:       | :white_check_mark:   |
| uart_connected2_rx             |     :question:       |     :question:       |     :question:       | :white_check_mark:   |
| uart_connected2_tx             |     :question:       |     :question:       |     :question:       | :white_check_mark:   |
| uart_rx                        |     :question:       |     :question:       |     :question:       | :white_check_mark:   |
| uart_tx                        |     :question:       |     :question:       |     :question:       | :white_check_mark:   |
| wifi_ap                        |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_client                    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_exceptions                |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_extras                    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_server                    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_sta                       |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_udp_client                |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wifi_udp_server                |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |   :no_entry_sign:    |
| wire_connected1_pingpong       |         :x:          | :white_check_mark:   |     :question:       | :white_check_mark:   |
| wire_connected2_masterpingpong | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| wire_connected2_slavepingpong  | :white_check_mark:   | :white_check_mark:   |     :question:       | :white_check_mark:   |
| test_onewire_DS18x20           |         :x:          |         :x:          |     :question:       |     :question:       |