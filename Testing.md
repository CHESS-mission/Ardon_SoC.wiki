# Modelsim Scripts
I mainly use SpinalHDLs simulation environment to test the components. Nevertheless, some modelsim .do files are in the Modelsim folder

# Testbenches
APB testbench can be found [in this workshop](https://github.com/SpinalHDL/SpinalWorkshop/blob/workshop/src/test/scala/workshop/pwm/ApbPwmTester.scala). I'll need to modify this to fit our APB test

## Watchdog Sim
The watchdog simulation does the following tests:
1. Print all input / output signals
2. Reset the counter multiple times and check that no interrupt signal occures
3. Change the counter_trigger_value and check that the interrupt is triggered after the right time
4. Activate and Deactivate the watchdog and check that no interrupt occures while deactivated and one occures if activated
5. **ToDo: Tests combining 2 to 4**
