TEST="apbuart_config_test"
VERBOS=UVM_MEDIUM
VERIF_DIR := $(realpath ../../verilator-uvm-apbuart)
RTL 		:= 	$(VERIF_DIR)/design
TB			:=  $(VERIF_DIR)/uvm_tb
UVM_LIB	:=  $(VERIF_DIR)/uvm_lib/uvm-verilator/src

# Verilator binary to use, e.g. make VERILATOR=/path/to/verilator-5.055/bin/verilator
VERILATOR	?= verilator

# Verilator 5.055 used by `make regress` (newest master build, see tools/update_verilator.sh).
# Override with: make regress VERILATOR_5055=/path/to/verilator-5.055/bin/verilator
VERILATOR_5055	?= $(realpath $(VERIF_DIR)/../tools/verilator-latest/bin/verilator)

#------------------------------------------------------------------------------
# Testbench fixes: extra changes added on top of the original testbench.
# ON by default (1). Pass 0 to turn one off, e.g. make compile FIX_MON_START=0
#   FIX_OOB       : drop out-of-range bit-select writes instead of letting Verilator
#                   wrap them onto low bits (frame length 5/6/7).
#                   uvm_tb/uart_monitor.sv and design/uart_rx_BB.sv
#   FIX_MON_START : UART monitor only accepts a start bit after the line has been
#                   high, so there's no phantom start bit at the first clock.
#                   uvm_tb/uart_monitor.sv
FIX_OOB			?= 1
FIX_MON_START	?= 1

#------------------------------------------------------------------------------
# Verilator workarounds from the Verilator 5.040 UVM user guide, section 5.5.
# Not needed on Verilator 5.054/5.055. OFF by default (0). Pass 1 to turn one on.
#   WA_MODPORT     : no modports, use clocking blocks directly       (5.5.1)
#   WA_UVM_DO_WITH : randomize + `uvm_send instead of `uvm_do_with  (5.5.2)
#   WA_SEQR        : uvm_sequencer#(T,T) instead of #(T)             (5.5.3)
#   WA_SVA_SEQ     : drop the `throughout` sequences                 (5.5.4)
#   WA_SVA_DELAY   : |=> instead of |-> ##1                          (5.5.4)
#   WA_SVA_AND     : drop Check#7 (sequence `and`)                   (5.5.4)
#   WA_FRAMELEN    : frame_len fixed to 8 instead of 5..8 (not in the guide)
WA_MODPORT		?= 0
WA_UVM_DO_WITH	?= 0
WA_SEQR			?= 0
WA_SVA_SEQ		?= 0
WA_SVA_DELAY	?= 0
WA_SVA_AND		?= 0
WA_FRAMELEN		?= 0

TB_SWITCHES		:= FIX_OOB FIX_MON_START WA_MODPORT WA_UVM_DO_WITH WA_SEQR \
				   WA_SVA_SEQ WA_SVA_DELAY WA_SVA_AND WA_FRAMELEN
TB_DEFINES		:= $(strip $(foreach v,$(TB_SWITCHES),$(if $(filter 1,$($(v))),+define+$(v))))

#------------------------
ARG_VERILATOR				+=	--exe
ARG_VERILATOR				+=	--binary 
ARG_VERILATOR				+=	--build
ARG_VERILATOR				+=	--cc
ARG_VERILATOR				+=	 -sv
ARG_VERILATOR				+=	--timescale 1ns/100ps
ARG_VERILATOR				+=	--j 1
ARG_VERILATOR				+=	--timing
ARG_VERILATOR				+=	--trace
ARG_VERILATOR				+=	--assert
ARG_VERILATOR				+=	--coverage
ARG_VERILATOR				+=	--hierarchical
ARG_VERILATOR				+=	--x-assign unique

DISABLED_WARNINGS		+=	-Wno-SIDEEFFECT
DISABLED_WARNINGS		+=	-Wno-fatal
DISABLED_WARNINGS		+=	-Wno-lint
DISABLED_WARNINGS		+=	-Wno-style
DISABLED_WARNINGS		+=	+define+UVM_NO_DPI  

TEST_LIST = apbuart_config_test
include $(VERIF_DIR)/sim/test_list.mk

all_tests: $(TEST_LIST)
UVM_TEST_NAME = $@

compile:
	@ echo "-----------------------------"
	@ echo "      ---COMPILATION---"
	@ echo "-----------------------------"
	@ echo "Testbench defines: $(if $(TB_DEFINES),$(TB_DEFINES),(none))"
	$(VERILATOR) $(ARG_VERILATOR) --top-module testbench_top --Mdir apb_uart_obj_dir -o apb_uart_simv $(DISABLED_WARNINGS) $(TB_DEFINES) \
	-I$(RTL) -I$(TB) -I$(UVM_LIB) $(UVM_LIB)/uvm_pkg.sv $(UVM_LIB)/uvm.sv $(RTL)/apb_uart_top.sv $(TB)/testbench.sv  

sim:	
	@ echo "-----------------------------"
	@ echo "       ---SIMULATION---"
	@ echo "-----------------------------"
	./apb_uart_obj_dir/apb_uart_simv +UVM_TESTNAME=$(TEST) +UVM_VERBOSITY=$(VERBOS)

$(TEST_LIST):
	@ echo "-----------------------------"
	@ echo "       ---SIMULATION---"
	@ echo "-----------------------------"
	./apb_uart_obj_dir/apb_uart_simv +UVM_TESTNAME=$(UVM_TEST_NAME) +UVM_VERBOSITY=$(VERBOS)

cov:	
	@ echo "-------------------------------"
	@ echo "---Coverage Report Generated---"
	@ echo "-------------------------------"
	verilator_coverage --annotate cov_dir coverage.dat
	verilator_coverage --write-info coverage.info coverage.dat
	genhtml --branch-coverage --function-coverage coverage.info -o cov_html
	google-chrome cov_html/index.html

clean:
	@ echo "-----------------------------"
	@ echo "       ---CLEANING---"
	@ echo "-----------------------------"
	rm -rf apb_uart_obj_dir/ *.vcd coverage.dat coverage.info cov_html/ cov_dir/ *.log 

run:
	make clean compile sim

#------------------------------------------------------------------------------
# Regression: clean, compile with Verilator 5.055, run every test in TEST_LIST
# (sim/test_list.mk) with the default arguments, and print a summary.
# Per-test logs: regress_<test>.log, summary: regress_summary.log.
# Exits non-zero if any test fails. FIX_*/WA_* switches pass through,
# e.g. make regress FIX_MON_START=0
regress:
	@ test -n "$(VERILATOR_5055)" && test -x "$(VERILATOR_5055)" || \
	  { echo "ERROR: Verilator 5.055 not found. Pass VERILATOR_5055=/path/to/verilator"; exit 1; }
	@ $(VERILATOR_5055) --version | grep -q '5\.055' || \
	  { echo "ERROR: $(VERILATOR_5055) is not 5.055: $$($(VERILATOR_5055) --version)"; exit 1; }
	@ $(MAKE) --no-print-directory clean
	@ $(MAKE) --no-print-directory compile VERILATOR=$(VERILATOR_5055)
	@ echo "-----------------------------"
	@ echo "       ---REGRESSION---"
	@ echo "-----------------------------"
	@ pass=0; fail=0; \
	{ echo "Verilator : $$($(VERILATOR_5055) --version)"; \
	  echo "Defines   : $(if $(TB_DEFINES),$(TB_DEFINES),(none))"; } | tee regress_summary.log; \
	for t in $(TEST_LIST); do \
	  ./apb_uart_obj_dir/apb_uart_simv +UVM_TESTNAME=$$t +UVM_VERBOSITY=$(VERBOS) > regress_$$t.log 2>&1; rc=$$?; \
	  if [ $$rc -eq 0 ] && grep -q 'TEST PASS' regress_$$t.log; then r=PASS; pass=$$((pass+1)); \
	  else r=FAIL; fail=$$((fail+1)); fi; \
	  errs=$$(grep -m1 -oE '^UVM_ERROR *: *[0-9]+' regress_$$t.log | grep -oE '[0-9]+$$'); \
	  fats=$$(grep -m1 -oE '^UVM_FATAL *: *[0-9]+' regress_$$t.log | grep -oE '[0-9]+$$'); \
	  printf "%-28s %s  UVM_ERROR=%-3s UVM_FATAL=%-3s log=regress_%s.log\n" $$t $$r "$${errs:--}" "$${fats:--}" $$t | tee -a regress_summary.log; \
	done; \
	echo "PASSED $$pass / $$((pass+fail))" | tee -a regress_summary.log; \
	[ $$fail -eq 0 ]

