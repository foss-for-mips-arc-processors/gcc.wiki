HW Configuration Option | GCC support
---|---
addr_size | Only 32bits; for other widths please use tailored linker scripts.
aps_feature | N.A.
byte_order | full support.
bitscan_option | full support.
br_bc_entries | N.A.
br_pt_entries | N.A.
br_bc_full_tag | N.A.
br_rs_entries | N.A.
br_bc_tag_size | N.A.
br_tosq_entries | N.A.
br_fb_entries | N.A.
code_density | full support.
code_protect | N.A.
dccm_mem_cycles | Set to 2 cycles.
dccm_posedge | N.A.
dccm_mem_banks | N.A.
dc_mem_cycles | Set to 2 cycles.
dc_posedge | N.A.
dmp_unaligned | Always using unaligned for ARCv2.
ecc_exception | N.A.
external_interrupts | Full support for interrupt system.
ecc_option | N.A.
firq_option | Full support.
fpu_dp_option | Full support.
fpu_fma_option | Full support.
fpu_div_option | Full support.
has_actionpoints | N.A.
has_fpu | Full support.
has_interrupts | Full support.
has_mmu | N.A.
has_mpu | N.A.
has_timer_0 | N.A.
has_timer_1 | N.A.
    bool has_pct;
    bool has_rtt;
    bool has_smart;
    uint32_t intvbase_preset;
    uint32_t lpc_size;
    uint8_t mpu_num_regions;
    uint8_t mpy_option;
    uint32_t mmu_page_size_sel0;
    uint32_t mmu_page_size_sel1;
    uint32_t mmu_pae_enabled;
    uint32_t ntlb_num_entries;
    uint32_t num_actionpoints;
    uint32_t number_of_interrupts;
    uint32_t number_of_levels;
    uint32_t pct_counters;
    uint32_t pct_interrupt;
    uint32_t pc_size;
    uint32_t rgf_num_regs;
    uint32_t rgf_banked_regs;
    uint32_t rgf_num_banks;
    bool rtc_option;
    uint32_t rtt_feature_level;
    bool stack_checking;
    bool swap_option;
    uint32_t smar_stack_entries;
    uint32_t smart_implementation;
    uint32_t stlb_num_entries;
    uint32_t slc_size;
    uint32_t slc_line_size;
    uint32_t slc_ways;
    uint32_t slc_tag_banks;
    uint32_t slc_tram_delay;
    uint32_t slc_dbank_width;
    uint32_t slc_data_banks;
    uint32_t slc_dram_delay;
    bool slc_mem_bus_width;
    uint32_t slc_ecc_option;
    bool slc_data_halfcycle_steal;
    bool slc_data_add_pre_pipeline;
    bool uaux_option;
