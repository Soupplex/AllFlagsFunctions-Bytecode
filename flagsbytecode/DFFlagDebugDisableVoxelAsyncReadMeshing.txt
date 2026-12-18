FFlag     : DFFlagDebugDisableVoxelAsyncReadMeshing
RVA .data : 0xe092b80
XREFs     : 1 total (1 em runtime)
Insn RVA  : 0x561f0bf
Operação  : 0x561f0bf: cmp byte [flag], imm8 ; fn=0x561ef90..0x561f432

[Disassembly .text]
  === [Resumo do Efeito da FFlag no Engine (RBX::EngineSubsystem)] ===
    Classe  : RBX::EngineSubsystem (Inferido)
    Padrão  : DFFlagDebugDisableVoxelAsyncReadMeshing = false (default) [bool, mode=2]
    Papel   : Chave condicional (if/else gate) que ativa ou desativa este bloco de execução
    Fórmula : DebugDisableVoxelAsyncReadMeshing
  
  === [Contexto do Chamador (Parent Caller Stack Trace & RCX/RDX)] ===
    Caller @0x561d440 (in fn_0x561d2d0): call 0x561ef90  [rcx = rcx (this), arg2 = rdx/xmm1 (param_2)]
  
  === [Decompilacao C++ da Funcao 0x561ef90..0x561f432] ===
    // FFlag: DFFlagDebugDisableVoxelAsyncReadMeshing(false)
    // Co-flags: FFlagSmoothClusterChunkGenMoveVoxelBoxes(true), DFIntSpinMutexAttemptsBeforeYield(8)
    struct RBX::EngineSubsystem {
      /* +0x0 */ double  f64_0;
      /* +0x8 */ int32_t s32_8;
      /* +0xc */ uint8_t u8_c;
      /* +0xc0 */ void*   ptr_c0;
    };
    
    void RBX::EngineSubsystem::func_0x561ef90(RBX::EngineSubsystem* this, void* param_2, void* param_3, int64_t param_4, int64_t param_5, int64_t param_6, int64_t param_7, int64_t param_8) {
      void* local_0x40 = param_4;
      uint64_t local_0x6b8 = this;
      void* local_0x48 = param_6;
      uint64_t local_0x30;
    
      if (global_0xeeebe90 > (__readgsqword(0x58)->ptr_0[global_0xefa2978 * 8])[40]) {
        call_0x12e0(&sym_0xeeebe90);
    
        if (global_0xeeebe90 == -1) {
          local_0x30 = "Render";
          global_0xeeebe88 = call_0x3537670("Render", "readTask", -1, 255);
          call_0x13b0(&sym_0xeeebe90);
        }
      }
    
      uint64_t local_0x70 = 0;
      auto local_0x78 = 0;
      auto local_0x80 = 0;
      auto local_0x88 = 0;
      auto local_0x90 = global_0x9e28450;
      auto local_0x94 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x4);
      auto local_0x98 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x8);
      auto local_0x9c = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0xc);
      auto local_0xa0 = 0;
      auto local_0xa8 = 0;
      auto local_0xb0 = 0;
      auto local_0xb8 = 0;
      auto local_0xc0 = 0;
      auto local_0xc8 = 0;
      auto local_0xd0 = 0;
      auto local_0xd8 = 0;
      auto local_0xe0 = 0;
      auto local_0xf0 = param_2;
      auto local_0xf8 = param_3;
      auto local_0x100 = param_4;
      auto local_0x108 = param_5;
      auto local_0x110 = param_6;
      call_0x35368e0(&local_0x70, global_0xeeebe88, -1, 0, 0);
    
      if (param_8->ptr_0 != 0) {
        call_0x3537e50(&local_0x70, -1, 0);
      } else {
        if (this->ptr_c0->u8_15 != 0 && !DFFlagDebugDisableVoxelAsyncReadMeshing) { // current: false
          call_0x5626df0(this, param_3, param_5, param_7);
        } else {
          uint64_t local_0x120;
          call_0x5625d30(&local_0x120, this);
          uint64_t local_0x368;
    
          if (local_0x368 != 0) {
            if (FFlagSmoothClusterChunkGenMoveVoxelBoxes) { // current: true
              local_0x30 = param_5->ptr_0;
              uint64_t local_0x6c0;
              call_0x54f0180(&local_0x6c0, this);
              uint64_t local_0x7c0;
              call_0x54f0680(&local_0x7c0, &local_0x120);
              void* local_0x38 = &param_5->ptr_0->u64_20;
              uint64_t i_ecx = &local_0x7c0;
              uint8_t local_0x20 = 0;
              do { // L_0x561f147
                void* v1 = i_ecx;
                int64_t ret_0x33e5c60_23;
    
                if ((DFIntSpinMutexAttemptsBeforeYield > 0 ? DFIntSpinMutexAttemptsBeforeYield : 1) <= 0) {
                  ret_0x33e5c60_23 = call_0x33e5c60();
    
                  if ((uint8_t)ret_0x33e5c60_23 == 0) {
                    i_ecx = v1;
                    continue;
                  }
    
                  call_0x33e5d30(1);
                  i_ecx = 1;
                }
    
                int32_t i_edx = 0;
                int32_t atomic_14;
                do { // L_0x561f150
                  atomic_14 = atomic_exchange(&local_0x38->ptr_0, 1);
    
                  if ((atomic_14 != 0) == 0) {
                    break;
                  }
    
                  i_edx++;
                } while (i_edx < (DFIntSpinMutexAttemptsBeforeYield > 0 ? DFIntSpinMutexAttemptsBeforeYield : 1)); // loop -> L_0x561f150
    
                v1 = atomic_14;
                ret_0x33e5c60_23 = call_0x33e5c60();
    
                if ((uint8_t)ret_0x33e5c60_23 == 0) {
                  i_ecx = v1;
                  continue;
                }
    
                call_0x33e5d30(1);
                i_ecx = 1;
              } while (true); // loop -> L_0x561f147
    
              uint64_t local_0x370;
              call_0x54f0180(&local_0x370, &local_0x6c0);
              uint64_t local_0x470;
              call_0x54f0680(&local_0x470, &local_0x7c0);
              call_0x561c0a0(local_0x30, &local_0x370, &local_0x6b8);
              std::shared_ptr::_Decref(&local_0x470);
              call_0x54f46a0(&local_0x370);
              local_0x38->ptr_0 = 0;
              std::shared_ptr::_Decref(&local_0x7c0);
              call_0x54f46a0(&local_0x6c0);
              uint64_t local_0x50 = &local_0x370;
            } else {
              uint64_t local_0xa10;
              call_0x54f03f0(&local_0xa10, this);
              uint64_t local_0xb10;
              call_0x54f0780(&local_0xb10, &local_0x120);
              call_0x5625b30(param_5->ptr_0, &local_0xa10);
              std::shared_ptr::_Decref(&local_0xb10);
              call_0x54f46a0(&local_0xa10);
            }
          } else {
            auto local_0x58 = this->f64_0;
            auto local_0x60 = this->s32_8;
            auto local_0x64 = this->u8_c;
            call_0x56259d0(param_3->u64_0, &local_0x58);
          }
    
          if (local_0x368 != 0) {
            std::shared_ptr::_Decref(&local_0x120);
          }
    
          param_7->ptr_0--;
        }
    
        call_0x3537e50(&local_0x70, -1, 0);
      }
    
      call_0x54f46a0(this);
    
      if (param_2->ptr_8 != 0) {
        int32_t atomic_29 = atomic_fetch_sub(&param_2->ptr_8->u64_8, 1);
    
        if (atomic_29 == 1) {
          void* prev_s32_8 = param_2->ptr_8;
          param_2->ptr_8->vfunc_0x0(prev_s32_8);
          int32_t atomic_31 = atomic_fetch_sub(&param_2->ptr_8->s32_c, 1);
    
          if (atomic_31 == 1) {
            param_2->ptr_8->vfunc_0x8(prev_s32_8);
          }
        }
      }
    
      if (param_3->ptr_8 != 0) {
        int32_t atomic_33 = atomic_fetch_sub(&param_3->ptr_8->u64_8, 1);
    
        if (atomic_33 == 1) {
          void* prev_0x8_3 = param_3->ptr_8;
          param_3->ptr_8->vfunc_0x0(prev_0x8_3);
          int32_t atomic_35 = atomic_fetch_sub(&param_3->ptr_8->s32_c, 1);
    
          if (atomic_35 == 1) {
            param_3->ptr_8->vfunc_0x8(prev_0x8_3);
          }
        }
      }
    
      if (local_0x40->ptr_8 != 0) {
        int32_t atomic_37 = atomic_fetch_sub(&local_0x40->ptr_8->s32_c, 1);
    
        if (atomic_37 == 1) {
          local_0x40->ptr_8->vfunc_0x8();
        }
      }
    
      if (param_5->ptr_8 != 0) {
        int32_t atomic_39 = atomic_fetch_sub(&param_5->ptr_8->u64_8, 1);
    
        if (atomic_39 == 1) {
          void* prev_0x8_4 = param_5->ptr_8;
          param_5->ptr_8->vfunc_0x0(prev_0x8_4);
          int32_t atomic_41 = atomic_fetch_sub(&param_5->ptr_8->s32_c, 1);
    
          if (atomic_41 == 1) {
            param_5->ptr_8->vfunc_0x8(prev_0x8_4);
          }
        }
      }
    
      if (local_0x48->ptr_8 != 0) {
        int32_t atomic_43 = atomic_fetch_sub(&local_0x48->ptr_8->u64_8, 1);
    
        if (atomic_43 == 1) {
          void* prev_0x8_5 = local_0x48->ptr_8;
          local_0x48->ptr_8->vfunc_0x0(prev_0x8_5);
          int32_t atomic_45 = atomic_fetch_sub(&local_0x48->ptr_8->s32_c, 1);
    
          if (atomic_45 == 1) {
            local_0x48->ptr_8->vfunc_0x8(prev_0x8_5);
            return;
          }
    
          return;
        }
      }
    }
  
  === [Instrucoes x86-64 Decodificadas (Alinhadas por RVA & Bytes)] ===
    0x561ef90 | 40 55                              | push rbp
    0x561ef92 | 53                                 | push rbx
    0x561ef93 | 56                                 | push rsi
    0x561ef94 | 57                                 | push rdi
    0x561ef95 | 41 54                              | push r12
    0x561ef97 | 41 55                              | push r13
    0x561ef99 | 41 56                              | push r14
    0x561ef9b | 41 57                              | push r15
    0x561ef9d | 48 8d ac 24 88 f3 ff ff            | lea rbp, [rsp - 0xc78]
    0x561efa5 | 48 81 ec 78 0d 00 00               | sub rsp, 0xd78
    0x561efac | 48 8b 05 f5 12 ae 08               | mov rax, qword ptr [rip + 0x8ae12f5] ; __security_cookie (0xe1002a8)
    0x561efb3 | 48 33 c4                           | xor rax, rsp
    0x561efb6 | 48 89 85 60 0c 00 00               | mov qword ptr [rbp + 0xc60], rax
    0x561efbd | 49 8b c1                           | mov rax, r9
    0x561efc0 | 48 89 44 24 40                     | mov qword ptr [rsp + 0x40], rax
    0x561efc5 | 4d 8b f0                           | mov r14, r8
    0x561efc8 | 4c 8b ea                           | mov r13, rdx
    0x561efcb | 48 8b f1                           | mov rsi, rcx
    0x561efce | 48 89 8d b8 05 00 00               | mov qword ptr [rbp + 0x5b8], rcx
    0x561efd5 | 48 89 55 f0                        | mov qword ptr [rbp - 0x10], rdx
    0x561efd9 | 4c 89 45 f8                        | mov qword ptr [rbp - 0x8], r8
    0x561efdd | 48 89 45 00                        | mov qword ptr [rbp], rax
    0x561efe1 | 4c 8b bd e0 0c 00 00               | mov r15, qword ptr [rbp + 0xce0]
    0x561efe8 | 4c 89 7d 08                        | mov qword ptr [rbp + 0x8], r15
    0x561efec | 48 8b 85 e8 0c 00 00               | mov rax, qword ptr [rbp + 0xce8]
    0x561eff3 | 48 89 44 24 48                     | mov qword ptr [rsp + 0x48], rax
    0x561eff8 | 48 89 45 10                        | mov qword ptr [rbp + 0x10], rax
    0x561effc | 4c 8b a5 f0 0c 00 00               | mov r12, qword ptr [rbp + 0xcf0]
    0x561f003 | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x561f00c | 8b 05 66 39 98 09                  | mov eax, dword ptr [rip + 0x9983966] ; [0xefa2978]
    0x561f012 | ba 28 00 00 00                     | mov edx, 0x28
    0x561f017 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x561f01b | 48 c7 c3 ff ff ff ff               | mov rbx, -0x1
    0x561f022 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x561f025 | 39 05 65 ce 8c 09                  | cmp dword ptr [rip + 0x98cce65], eax ; [0xeeebe90]
    0x561f02b | 0f 8f 96 03 00 00                  | jg 0x561f3c7
    L_0x561f031:
    0x561f031 | 0f 57 c0                           | xorps xmm0, xmm0
    0x561f034 | 66 0f 7f 44 24 70                  | movdqa xmmword ptr [rsp + 0x70], xmm0
    0x561f03a | 0f 57 c9                           | xorps xmm1, xmm1
    0x561f03d | 66 0f 7f 4d 80                     | movdqa xmmword ptr [rbp - 0x80], xmm1
    0x561f042 | 66 0f 6f 05 06 94 80 04            | movdqa xmm0, xmmword ptr [rip + 0x4809406] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x561f04a | 66 0f 7f 45 90                     | movdqa xmmword ptr [rbp - 0x70], xmm0
    0x561f04f | 66 0f 7f 4d a0                     | movdqa xmmword ptr [rbp - 0x60], xmm1
    0x561f054 | 33 c0                              | xor eax, eax
    0x561f056 | 48 89 45 b0                        | mov qword ptr [rbp - 0x50], rax
    0x561f05a | 48 89 45 b8                        | mov qword ptr [rbp - 0x48], rax
    0x561f05e | 48 89 45 c0                        | mov qword ptr [rbp - 0x40], rax
    0x561f062 | 48 89 45 c8                        | mov qword ptr [rbp - 0x38], rax
    0x561f066 | 89 45 d0                           | mov dword ptr [rbp - 0x30], eax
    0x561f069 | 48 89 45 d8                        | mov qword ptr [rbp - 0x28], rax
    0x561f06d | 48 89 45 e0                        | mov qword ptr [rbp - 0x20], rax
    0x561f071 | 88 44 24 20                        | mov byte ptr [rsp + 0x20], al
    0x561f075 | 45 33 c9                           | xor r9d, r9d
    0x561f078 | 4c 8b c3                           | mov r8, rbx
    0x561f07b | 48 8b 15 06 ce 8c 09               | mov rdx, qword ptr [rip + 0x98cce06] ; [0xeeebe88]
    0x561f082 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f087 | e8 54 78 f1 fd                     | call 0x35368e0
    0x561f08c | 90                                 | nop
    0x561f08d | 48 8b 85 f8 0c 00 00               | mov rax, qword ptr [rbp + 0xcf8]
    0x561f094 | 0f b6 10                           | movzx edx, byte ptr [rax]
    0x561f097 | 90                                 | nop
    0x561f098 | 84 d2                              | test dl, dl
    0x561f09a | 74 16                              | je 0x561f0b2
    0x561f09c | 45 33 c0                           | xor r8d, r8d
    0x561f09f | 48 8b d3                           | mov rdx, rbx
    0x561f0a2 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f0a7 | e8 a4 8d f1 fd                     | call 0x3537e50
    0x561f0ac | 90                                 | nop
    0x561f0ad | e9 fa 01 00 00                     | jmp 0x561f2ac
    L_0x561f0b2:
    0x561f0b2 | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x561f0b9 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x561f0bd | 74 1f                              | je 0x561f0de
    0x561f0bf | 80 3d ba 3a a7 08 00               | cmp byte ptr [rip + 0x8a73aba], 0x0 ; DFFlagDebugDisableVoxelAsyncReadMeshing
    0x561f0c6 | 75 16                              | jne 0x561f0de
    0x561f0c8 | 4d 8b cc                           | mov r9, r12
    0x561f0cb | 4d 8b c7                           | mov r8, r15
    0x561f0ce | 49 8b d6                           | mov rdx, r14
    0x561f0d1 | 48 8b ce                           | mov rcx, rsi
    0x561f0d4 | e8 17 7d 00 00                     | call 0x5626df0
    0x561f0d9 | e9 bd 01 00 00                     | jmp 0x561f29b
    L_0x561f0de:
    0x561f0de | 48 8b d6                           | mov rdx, rsi
    0x561f0e1 | 48 8d 4d 20                        | lea rcx, [rbp + 0x20]
    0x561f0e5 | e8 46 6c 00 00                     | call 0x5625d30
    0x561f0ea | 90                                 | nop
    0x561f0eb | 80 bd 68 02 00 00 00               | cmp byte ptr [rbp + 0x268], 0x0
    0x561f0f2 | 0f 84 65 01 00 00                  | je 0x561f25d
    0x561f0f8 | 48 8b d6                           | mov rdx, rsi
    0x561f0fb | 80 3d c6 3a a7 08 00               | cmp byte ptr [rip + 0x8a73ac6], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x561f102 | 0f 84 0d 01 00 00                  | je 0x561f215
    0x561f108 | 49 8b 3f                           | mov rdi, qword ptr [r15]
    0x561f10b | 48 89 7c 24 30                     | mov qword ptr [rsp + 0x30], rdi
    0x561f110 | 48 8d 8d c0 05 00 00               | lea rcx, [rbp + 0x5c0]
    0x561f117 | e8 64 10 ed ff                     | call 0x54f0180
    0x561f11c | 90                                 | nop
    0x561f11d | 48 8d 55 20                        | lea rdx, [rbp + 0x20]
    0x561f121 | 48 8d 8d c0 06 00 00               | lea rcx, [rbp + 0x6c0]
    0x561f128 | e8 53 15 ed ff                     | call 0x54f0680
    0x561f12d | 90                                 | nop
    0x561f12e | 48 8d 47 20                        | lea rax, [rdi + 0x20]
    0x561f132 | 48 89 44 24 38                     | mov qword ptr [rsp + 0x38], rax
    0x561f137 | 8b 05 73 af a4 08                  | mov eax, dword ptr [rip + 0x8a4af73] ; DFIntSpinMutexAttemptsBeforeYield
    0x561f13d | bf 01 00 00 00                     | mov edi, 0x1
    0x561f142 | 85 c0                              | test eax, eax
    0x561f144 | 0f 4f f8                           | cmovg edi, eax
    L_0x561f147:
    0x561f147 | 33 d2                              | xor edx, edx
    0x561f149 | 85 ff                              | test edi, edi
    0x561f14b | 7e 1e                              | jle 0x561f16b
    0x561f14d | 0f 1f 00                           | nop
    L_0x561f150:
    0x561f150 | b9 01 00 00 00                     | mov ecx, 0x1
    0x561f155 | 48 8b 44 24 38                     | mov rax, qword ptr [rsp + 0x38]
    0x561f15a | 87 08                              | xchg dword ptr [rax], ecx
    0x561f15c | 85 c9                              | test ecx, ecx
    0x561f15e | 0f 95 c0                           | setne al
    0x561f161 | 84 c0                              | test al, al
    0x561f163 | 74 18                              | je 0x561f17d
    0x561f165 | ff c2                              | inc edx
    0x561f167 | 3b d7                              | cmp edx, edi
    0x561f169 | 7c e5                              | jl 0x561f150
    L_0x561f16b:
    0x561f16b | e8 f0 6a dc fd                     | call 0x33e5c60
    0x561f170 | 84 c0                              | test al, al
    0x561f172 | 74 d3                              | je 0x561f147
    0x561f174 | b1 01                              | mov cl, 0x1
    0x561f176 | e8 b5 6b dc fd                     | call 0x33e5d30
    0x561f17b | eb ca                              | jmp 0x561f147
    L_0x561f17d:
    0x561f17d | 48 8d 85 70 02 00 00               | lea rax, [rbp + 0x270]
    0x561f184 | 48 89 44 24 50                     | mov qword ptr [rsp + 0x50], rax
    0x561f189 | 48 8d 95 c0 05 00 00               | lea rdx, [rbp + 0x5c0]
    0x561f190 | 48 8d 8d 70 02 00 00               | lea rcx, [rbp + 0x270]
    0x561f197 | e8 e4 0f ed ff                     | call 0x54f0180
    0x561f19c | 90                                 | nop
    0x561f19d | 48 8d 95 c0 06 00 00               | lea rdx, [rbp + 0x6c0]
    0x561f1a4 | 48 8d 8d 70 03 00 00               | lea rcx, [rbp + 0x370]
    0x561f1ab | e8 d0 14 ed ff                     | call 0x54f0680
    0x561f1b0 | 90                                 | nop
    0x561f1b1 | 48 8d 85 70 02 00 00               | lea rax, [rbp + 0x270]
    0x561f1b8 | 48 89 44 24 50                     | mov qword ptr [rsp + 0x50], rax
    0x561f1bd | 4c 8d 85 b8 05 00 00               | lea r8, [rbp + 0x5b8]
    0x561f1c4 | 48 8d 95 70 02 00 00               | lea rdx, [rbp + 0x270]
    0x561f1cb | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x561f1d0 | e8 cb ce ff ff                     | call 0x561c0a0
    0x561f1d5 | 90                                 | nop
    0x561f1d6 | 48 8d 8d 70 03 00 00               | lea rcx, [rbp + 0x370]
    0x561f1dd | e8 de 56 ed ff                     | call 0x54f48c0 ; std::shared_ptr::_Decref
    0x561f1e2 | 48 8d 8d 70 02 00 00               | lea rcx, [rbp + 0x270]
    0x561f1e9 | e8 b2 54 ed ff                     | call 0x54f46a0
    0x561f1ee | 90                                 | nop
    0x561f1ef | 90                                 | nop
    0x561f1f0 | 48 8b 44 24 38                     | mov rax, qword ptr [rsp + 0x38]
    0x561f1f5 | c7 00 00 00 00 00                  | mov dword ptr [rax], 0x0
    0x561f1fb | 48 8d 8d c0 06 00 00               | lea rcx, [rbp + 0x6c0]
    0x561f202 | e8 b9 56 ed ff                     | call 0x54f48c0 ; std::shared_ptr::_Decref
    0x561f207 | 48 8d 8d c0 05 00 00               | lea rcx, [rbp + 0x5c0]
    0x561f20e | e8 8d 54 ed ff                     | call 0x54f46a0
    0x561f213 | eb 6f                              | jmp 0x561f284
    L_0x561f215:
    0x561f215 | 48 8d 8d 10 09 00 00               | lea rcx, [rbp + 0x910]
    0x561f21c | e8 cf 11 ed ff                     | call 0x54f03f0
    0x561f221 | 90                                 | nop
    0x561f222 | 48 8d 55 20                        | lea rdx, [rbp + 0x20]
    0x561f226 | 48 8d 8d 10 0a 00 00               | lea rcx, [rbp + 0xa10]
    0x561f22d | e8 4e 15 ed ff                     | call 0x54f0780
    0x561f232 | 90                                 | nop
    0x561f233 | 48 8d 95 10 09 00 00               | lea rdx, [rbp + 0x910]
    0x561f23a | 49 8b 0f                           | mov rcx, qword ptr [r15]
    0x561f23d | e8 ee 68 00 00                     | call 0x5625b30
    0x561f242 | 90                                 | nop
    0x561f243 | 48 8d 8d 10 0a 00 00               | lea rcx, [rbp + 0xa10]
    0x561f24a | e8 71 56 ed ff                     | call 0x54f48c0 ; std::shared_ptr::_Decref
    0x561f24f | 48 8d 8d 10 09 00 00               | lea rcx, [rbp + 0x910]
    0x561f256 | e8 45 54 ed ff                     | call 0x54f46a0
    0x561f25b | eb 27                              | jmp 0x561f284
    L_0x561f25d:
    0x561f25d | f2 0f 10 06                        | movsd xmm0, qword ptr [rsi]
    0x561f261 | f2 0f 11 44 24 58                  | movsd qword ptr [rsp + 0x58], xmm0
    0x561f267 | 8b 46 08                           | mov eax, dword ptr [rsi + 0x8]
    0x561f26a | 89 44 24 60                        | mov dword ptr [rsp + 0x60], eax
    0x561f26e | 0f b6 46 0c                        | movzx eax, byte ptr [rsi + 0xc]
    0x561f272 | 89 44 24 64                        | mov dword ptr [rsp + 0x64], eax
    0x561f276 | 48 8d 54 24 58                     | lea rdx, [rsp + 0x58]
    0x561f27b | 49 8b 0e                           | mov rcx, qword ptr [r14]
    0x561f27e | e8 4d 67 00 00                     | call 0x56259d0
    0x561f283 | 90                                 | nop
    L_0x561f284:
    0x561f284 | 80 bd 68 02 00 00 00               | cmp byte ptr [rbp + 0x268], 0x0
    0x561f28b | 74 09                              | je 0x561f296
    0x561f28d | 48 8d 4d 20                        | lea rcx, [rbp + 0x20]
    0x561f291 | e8 2a 56 ed ff                     | call 0x54f48c0 ; std::shared_ptr::_Decref
    L_0x561f296:
    0x561f296 | f0 41 ff 0c 24                     | lock dec dword ptr [r12]
    L_0x561f29b:
    0x561f29b | 45 33 c0                           | xor r8d, r8d
    0x561f29e | 48 8b d3                           | mov rdx, rbx
    0x561f2a1 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f2a6 | e8 a5 8b f1 fd                     | call 0x3537e50
    0x561f2ab | 90                                 | nop
    L_0x561f2ac:
    0x561f2ac | 48 8b ce                           | mov rcx, rsi
    0x561f2af | e8 ec 53 ed ff                     | call 0x54f46a0
    0x561f2b4 | 90                                 | nop
    0x561f2b5 | 49 8b 7d 08                        | mov rdi, qword ptr [r13 + 0x8]
    0x561f2b9 | 48 85 ff                           | test rdi, rdi
    0x561f2bc | 74 2a                              | je 0x561f2e8
    0x561f2be | 8b c3                              | mov eax, ebx
    0x561f2c0 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f2c5 | 83 f8 01                           | cmp eax, 0x1
    0x561f2c8 | 75 1e                              | jne 0x561f2e8
    0x561f2ca | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f2cd | 48 8b cf                           | mov rcx, rdi
    0x561f2d0 | ff 10                              | call qword ptr [rax]
    0x561f2d2 | 8b c3                              | mov eax, ebx
    0x561f2d4 | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f2d9 | 83 f8 01                           | cmp eax, 0x1
    0x561f2dc | 75 0a                              | jne 0x561f2e8
    0x561f2de | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f2e1 | 48 8b cf                           | mov rcx, rdi
    0x561f2e4 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f2e7 | 90                                 | nop
    L_0x561f2e8:
    0x561f2e8 | 49 8b 7e 08                        | mov rdi, qword ptr [r14 + 0x8]
    0x561f2ec | 48 85 ff                           | test rdi, rdi
    0x561f2ef | 74 2a                              | je 0x561f31b
    0x561f2f1 | 8b c3                              | mov eax, ebx
    0x561f2f3 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f2f8 | 83 f8 01                           | cmp eax, 0x1
    0x561f2fb | 75 1e                              | jne 0x561f31b
    0x561f2fd | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f300 | 48 8b cf                           | mov rcx, rdi
    0x561f303 | ff 10                              | call qword ptr [rax]
    0x561f305 | 8b c3                              | mov eax, ebx
    0x561f307 | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f30c | 83 f8 01                           | cmp eax, 0x1
    0x561f30f | 75 0a                              | jne 0x561f31b
    0x561f311 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f314 | 48 8b cf                           | mov rcx, rdi
    0x561f317 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f31a | 90                                 | nop
    L_0x561f31b:
    0x561f31b | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x561f320 | 48 8b 49 08                        | mov rcx, qword ptr [rcx + 0x8]
    0x561f324 | 48 85 c9                           | test rcx, rcx
    0x561f327 | 74 13                              | je 0x561f33c
    0x561f329 | 8b c3                              | mov eax, ebx
    0x561f32b | f0 0f c1 41 0c                     | lock xadd dword ptr [rcx + 0xc], eax
    0x561f330 | 83 f8 01                           | cmp eax, 0x1
    0x561f333 | 75 07                              | jne 0x561f33c
    0x561f335 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x561f338 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f33b | 90                                 | nop
    L_0x561f33c:
    0x561f33c | 49 8b 7f 08                        | mov rdi, qword ptr [r15 + 0x8]
    0x561f340 | 48 85 ff                           | test rdi, rdi
    0x561f343 | 74 2a                              | je 0x561f36f
    0x561f345 | 8b c3                              | mov eax, ebx
    0x561f347 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f34c | 83 f8 01                           | cmp eax, 0x1
    0x561f34f | 75 1e                              | jne 0x561f36f
    0x561f351 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f354 | 48 8b cf                           | mov rcx, rdi
    0x561f357 | ff 10                              | call qword ptr [rax]
    0x561f359 | 8b c3                              | mov eax, ebx
    0x561f35b | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f360 | 83 f8 01                           | cmp eax, 0x1
    0x561f363 | 75 0a                              | jne 0x561f36f
    0x561f365 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f368 | 48 8b cf                           | mov rcx, rdi
    0x561f36b | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f36e | 90                                 | nop
    L_0x561f36f:
    0x561f36f | 48 8b 7c 24 48                     | mov rdi, qword ptr [rsp + 0x48]
    0x561f374 | 48 8b 7f 08                        | mov rdi, qword ptr [rdi + 0x8]
    0x561f378 | 48 85 ff                           | test rdi, rdi
    0x561f37b | 74 27                              | je 0x561f3a4
    0x561f37d | 8b c3                              | mov eax, ebx
    0x561f37f | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f384 | 83 f8 01                           | cmp eax, 0x1
    0x561f387 | 75 1b                              | jne 0x561f3a4
    0x561f389 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f38c | 48 8b cf                           | mov rcx, rdi
    0x561f38f | ff 10                              | call qword ptr [rax]
    0x561f391 | f0 0f c1 5f 0c                     | lock xadd dword ptr [rdi + 0xc], ebx
    0x561f396 | 83 fb 01                           | cmp ebx, 0x1
    0x561f399 | 75 09                              | jne 0x561f3a4
    0x561f39b | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f39e | 48 8b cf                           | mov rcx, rdi
    0x561f3a1 | ff 50 08                           | call qword ptr [rax + 0x8]
    L_0x561f3a4:
    0x561f3a4 | 48 8b 8d 60 0c 00 00               | mov rcx, qword ptr [rbp + 0xc60]
    0x561f3ab | 48 33 cc                           | xor rcx, rsp
    0x561f3ae | e8 dd 58 50 03                     | call 0x8b24c90 ; __security_check_cookie
    0x561f3b3 | 48 81 c4 78 0d 00 00               | add rsp, 0xd78
    0x561f3ba | 41 5f                              | pop r15
    0x561f3bc | 41 5e                              | pop r14
    0x561f3be | 41 5d                              | pop r13
    0x561f3c0 | 41 5c                              | pop r12
    0x561f3c2 | 5f                                 | pop rdi
    0x561f3c3 | 5e                                 | pop rsi
    0x561f3c4 | 5b                                 | pop rbx
    0x561f3c5 | 5d                                 | pop rbp
    0x561f3c6 | c3                                 | ret
    L_0x561f3c7:
    0x561f3c7 | 48 8d 0d c2 ca 8c 09               | lea rcx, [rip + 0x98ccac2] ; [0xeeebe90]
    0x561f3ce | e8 0d 1f 9e fa                     | call 0x12e0
    0x561f3d3 | 39 1d b7 ca 8c 09                  | cmp dword ptr [rip + 0x98ccab7], ebx ; [0xeeebe90]
    0x561f3d9 | 0f 85 52 fc ff ff                  | jne 0x561f031
    0x561f3df | 48 8d 05 77 43 02 05               | lea rax, [rip + 0x5024377] ; "readTask"
    0x561f3e6 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x561f3eb | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x561f3f0 | 48 81 ea fd 80 00 00               | sub rdx, 0x80fd
    0x561f3f7 | 48 8d 05 73 d1 83 04               | lea rax, [rip + 0x483d173] ; "Render"
    0x561f3fe | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x561f403 | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x561f408 | 48 81 e9 39 98 00 00               | sub rcx, 0x9839
    0x561f40f | 41 b1 ff                           | mov r9b, 0xff
    0x561f412 | 44 8b c3                           | mov r8d, ebx
    0x561f415 | e8 56 82 f1 fd                     | call 0x3537670
    0x561f41a | 48 89 05 67 ca 8c 09               | mov qword ptr [rip + 0x98cca67], rax ; [0xeeebe88]
    0x561f421 | 48 8d 0d 68 ca 8c 09               | lea rcx, [rip + 0x98cca68] ; [0xeeebe90]
    0x561f428 | e8 83 1f 9e fa                     | call 0x13b0
    0x561f42d | e9 ff fb ff ff                     | jmp 0x561f031
  
  === [Sub-Rotina Chamada: 0x5626df0..0x56271ba via call @0x561f0d4 (Direct Engine Sub-Call)] ===
    // Flags: FFlagDebugGridNoiseChannel(false)
    struct SubObj_0x5626df0 {
      /* +0xd */ uint8_t u8_d;
      /* +0xc0 */ void*   ptr_c0;
      /* +0xf0 */ uint64_t u64_f0;
    };
    
    void SubObj_0x5626df0::func_0x5626df0(SubObj_0x5626df0* this, void* param_2, void* param_3, int64_t param_4) {
      uint64_t local_0x30;
    
      if (global_0xeeebe30 > (__readgsqword(0x58)->ptr_0[global_0xefa2978 * 8])[40]) {
        call_0x12e0(&sym_0xeeebe30);
    
        if (global_0xeeebe30 == -1) {
          local_0x30 = "Render";
          global_0xeeebe28 = call_0x3537670("Render", "readChunk_async", -1, 255);
          call_0x13b0(&sym_0xeeebe30);
        }
      }
    
      uint64_t local_0xb0 = 0;
      uint64_t local_0x20 = 0;
      auto local_0xb8 = 0;
      auto local_0xc0 = 0;
      auto local_0xc8 = 0;
      auto local_0xd0 = global_0x9e28450;
      auto local_0xd4 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x4);
      auto local_0xd8 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x8);
      auto local_0xdc = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0xc);
      auto local_0xe0 = 0;
      auto local_0xe8 = 0;
      auto local_0xf0 = 0;
      auto local_0xf8 = 0;
      auto local_0x100 = 0;
      auto local_0x108 = 0;
      auto local_0x110 = 0;
      auto local_0x118 = 0;
      auto local_0x120 = 0;
      call_0x35368e0(&local_0xb0, global_0xeeebe28, -1, 0, 0);
      uint64_t local_0x80;
      auto* f_c0 = this->ptr_c0;
      call_0x4a13c80(&this->u64_10, &local_0x80, ((f_c0->u8_15 != 0 ? 3 : (f_c0->s32_14 != 0) + 1) + 2) << this->u8_d);
      uint64_t local_0x298 = global_0xa0351c0;
      int32_t v1 = 3;
    
      if (FFlagDebugGridNoiseChannel) { // current: false
        local_0x30 = 3;
        v1 = 4;
      }
    
      void* local_0x70 = &local_0x298;
      int64_t local_0x78 = v1;
      local_0x20 = this->u8_d;
      auto local_0xa0 = local_0x70;
      uint64_t local_0x74;
      auto local_0xa4 = local_0x74;
      auto local_0xa8 = local_0x78;
      uint64_t local_0x7c;
      auto local_0xac = local_0x7c;
      uint64_t local_0x130;
      auto* f_c0_2 = this->ptr_c0;
      auto v2 = f_c0_2->vfunc_0x28(f_c0_2, &local_0x130, &local_0x80, &local_0xa0, this->u8_d);
      auto ret_0x42b40b0_7 = call_0x42b40b0(56);
      local_0x30 = ret_0x42b40b0_7;
      int64_t v3 = ret_0x42b40b0_7;
    
      if (ret_0x42b40b0_7 != 0) {
        memset(&ret_0x42b40b0_7->u64_0, 0, 16);
        ret_0x42b40b0_7->s32_8 = 1;
        ret_0x42b40b0_7->s32_c = 1;
        ret_0x42b40b0_7->u64_0 = &sym_0xa63b6d8;
        call_0x4a9b770(ret_0x42b40b0_7 + 0x10, v2);
      } else {
        v3 = 0;
      }
    
      void* local_0x40 = v3;
      auto local_0x38 = v3 + 0x10;
      call_0x856330(&this->u64_f0, &local_0x38);
    
      if (local_0x40 != 0) {
        int32_t atomic_10 = atomic_fetch_sub(&local_0x40->u64_8, 1);
    
        if (atomic_10 == 1) {
          local_0x40->vfunc_0x0(local_0x40);
          int32_t atomic_12 = atomic_fetch_sub(&local_0x40->s32_c, 1);
    
          if (atomic_12 == 1) {
            local_0x40->vfunc_0x8();
          }
        }
      }
    
      call_0x4a9ba00(&local_0x130);
      uint64_t local_0x158 = 0;
    
      if (param_2->ptr_8 != 0) {
        param_2->ptr_8->u64_8++;
      }
    
      local_0x158 = param_2->u64_0;
      uint64_t local_0x168 = 0;
    
      if (param_3->ptr_8 != 0) {
        param_3->ptr_8->u64_8++;
      }
    
      local_0x168 = param_3->u64_0;
      void* prev_u64_f0 = this->u64_f0;
      uint64_t local_0x178;
      call_0x54f03f0(&local_0x178, this);
      local_0x30 = &local_0x158;
      auto ret_0x42b46c0_16 = call_0x42b46c0(320, 8);
      auto local_0x160 = param_2->ptr_8;
      auto local_0x170 = param_3->ptr_8;
      call_0x561c920(ret_0x42b46c0_16, &local_0x158);
      std::shared_ptr::_Decref(&local_0x158);
      auto local_0x48 = ret_0x42b46c0_16;
      auto local_0x50 = 320;
      auto local_0x58 = 8;
      auto local_0x60 = (&sym_0xa63b720 | 0x4ULL) & 0xfffffffffffffffdULL;
      call_0x4a9d320(prev_u64_f0, &local_0x48);
      call_0x3537e50(&local_0xb0, -1, 0);
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x5626df0..0x56271ba)] ===
    0x5626df0 | 48 89 5c 24 20                     | mov qword ptr [rsp + 0x20], rbx
    0x5626df5 | 55                                 | push rbp
    0x5626df6 | 56                                 | push rsi
    0x5626df7 | 57                                 | push rdi
    0x5626df8 | 41 54                              | push r12
    0x5626dfa | 41 55                              | push r13
    0x5626dfc | 41 56                              | push r14
    0x5626dfe | 41 57                              | push r15
    0x5626e00 | 48 8d ac 24 20 fe ff ff            | lea rbp, [rsp - 0x1e0]
    0x5626e08 | 48 81 ec e0 02 00 00               | sub rsp, 0x2e0
    0x5626e0f | 48 8b 05 92 94 ad 08               | mov rax, qword ptr [rip + 0x8ad9492] ; __security_cookie (0xe1002a8)
    0x5626e16 | 48 33 c4                           | xor rax, rsp
    0x5626e19 | 48 89 85 d0 01 00 00               | mov qword ptr [rbp + 0x1d0], rax
    0x5626e20 | 4d 8b e1                           | mov r12, r9
    0x5626e23 | 4d 8b f8                           | mov r15, r8
    0x5626e26 | 4c 8b f2                           | mov r14, rdx
    0x5626e29 | 48 8b f9                           | mov rdi, rcx
    0x5626e2c | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x5626e35 | 8b 05 3d bb 97 09                  | mov eax, dword ptr [rip + 0x997bb3d] ; [0xefa2978]
    0x5626e3b | ba 28 00 00 00                     | mov edx, 0x28
    0x5626e40 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x5626e44 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x5626e47 | 39 05 e3 4f 8c 09                  | cmp dword ptr [rip + 0x98c4fe3], eax ; [0xeeebe30]
    0x5626e4d | 0f 8f f8 02 00 00                  | jg 0x562714b
    L_0x5626e53:
    0x5626e53 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5626e56 | 66 0f 7f 45 b0                     | movdqa xmmword ptr [rbp - 0x50], xmm0
    0x5626e5b | 0f 57 c9                           | xorps xmm1, xmm1
    0x5626e5e | 66 0f 7f 4d c0                     | movdqa xmmword ptr [rbp - 0x40], xmm1
    0x5626e63 | 66 0f 6f 05 e5 15 80 04            | movdqa xmm0, xmmword ptr [rip + 0x48015e5] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x5626e6b | 66 0f 7f 45 d0                     | movdqa xmmword ptr [rbp - 0x30], xmm0
    0x5626e70 | 66 0f 7f 4d e0                     | movdqa xmmword ptr [rbp - 0x20], xmm1
    0x5626e75 | 45 33 ed                           | xor r13d, r13d
    0x5626e78 | 4c 89 6d f0                        | mov qword ptr [rbp - 0x10], r13
    0x5626e7c | 4c 89 6d f8                        | mov qword ptr [rbp - 0x8], r13
    0x5626e80 | 4c 89 6d 00                        | mov qword ptr [rbp], r13
    0x5626e84 | 4c 89 6d 08                        | mov qword ptr [rbp + 0x8], r13
    0x5626e88 | 44 89 6d 10                        | mov dword ptr [rbp + 0x10], r13d
    0x5626e8c | 4c 89 6d 18                        | mov qword ptr [rbp + 0x18], r13
    0x5626e90 | 4c 89 6d 20                        | mov qword ptr [rbp + 0x20], r13
    0x5626e94 | 44 88 6c 24 20                     | mov byte ptr [rsp + 0x20], r13b
    0x5626e99 | 45 33 c9                           | xor r9d, r9d
    0x5626e9c | 4d 8d 45 ff                        | lea r8, [r13 - 0x1]
    0x5626ea0 | 48 8b 15 81 4f 8c 09               | mov rdx, qword ptr [rip + 0x98c4f81] ; [0xeeebe28]
    0x5626ea7 | 48 8d 4d b0                        | lea rcx, [rbp - 0x50]
    0x5626eab | e8 30 fa f0 fd                     | call 0x35368e0
    0x5626eb0 | 90                                 | nop
    0x5626eb1 | 48 8b 87 c0 00 00 00               | mov rax, qword ptr [rdi + 0xc0]
    0x5626eb8 | 41 8d 5d 03                        | lea ebx, [r13 + 0x3]
    0x5626ebc | 44 38 68 15                        | cmp byte ptr [rax + 0x15], r13b
    0x5626ec0 | 74 05                              | je 0x5626ec7
    0x5626ec2 | 44 8b c3                           | mov r8d, ebx
    0x5626ec5 | eb 0e                              | jmp 0x5626ed5
    L_0x5626ec7:
    0x5626ec7 | 45 8b c5                           | mov r8d, r13d
    0x5626eca | 44 38 68 14                        | cmp byte ptr [rax + 0x14], r13b
    0x5626ece | 41 0f 95 c0                        | setne r8b
    0x5626ed2 | 41 ff c0                           | inc r8d
    L_0x5626ed5:
    0x5626ed5 | 41 83 c0 02                        | add r8d, 0x2
    0x5626ed9 | 0f b6 4f 0d                        | movzx ecx, byte ptr [rdi + 0xd]
    0x5626edd | 41 d3 e0                           | shl r8d, cl
    0x5626ee0 | 48 8d 55 80                        | lea rdx, [rbp - 0x80]
    0x5626ee4 | 48 8d 4f 10                        | lea rcx, [rdi + 0x10]
    0x5626ee8 | e8 93 cd 3e ff                     | call 0x4a13c80
    0x5626eed | 66 0f 6f 05 cb e2 a0 04            | movdqa xmm0, xmmword ptr [rip + 0x4a0e2cb] ; {0x1, 0x0} [0xa0351c0]
    0x5626ef5 | f3 0f 7f 85 98 01 00 00            | movdqu xmmword ptr [rbp + 0x198], xmm0
    0x5626efd | c7 85 a8 01 00 00 02 00 00 00      | mov dword ptr [rbp + 0x1a8], 0x2
    0x5626f07 | 0f 57 c9                           | xorps xmm1, xmm1
    0x5626f0a | 33 c0                              | xor eax, eax
    0x5626f0c | 0f 11 8d ac 01 00 00               | movups xmmword ptr [rbp + 0x1ac], xmm1
    0x5626f13 | 0f 11 8d bc 01 00 00               | movups xmmword ptr [rbp + 0x1bc], xmm1
    0x5626f1a | 89 85 cc 01 00 00                  | mov dword ptr [rbp + 0x1cc], eax
    0x5626f20 | 38 05 b2 98 a5 08                  | cmp byte ptr [rip + 0x8a598b2], al ; FFlagDebugGridNoiseChannel
    0x5626f26 | 74 14                              | je 0x5626f3c
    0x5626f28 | 48 89 5c 24 30                     | mov qword ptr [rsp + 0x30], rbx
    0x5626f2d | 48 8b c3                           | mov rax, rbx
    0x5626f30 | 48 89 9d b0 01 00 00               | mov qword ptr [rbp + 0x1b0], rbx
    0x5626f37 | bb 04 00 00 00                     | mov ebx, 0x4
    L_0x5626f3c:
    0x5626f3c | 48 8b 8f c0 00 00 00               | mov rcx, qword ptr [rdi + 0xc0]
    0x5626f43 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x5626f46 | 4c 8b 50 28                        | mov r10, qword ptr [rax + 0x28]
    0x5626f4a | 0f b6 47 0d                        | movzx eax, byte ptr [rdi + 0xd]
    0x5626f4e | 48 8d 95 98 01 00 00               | lea rdx, [rbp + 0x198]
    0x5626f55 | 48 89 54 24 70                     | mov qword ptr [rsp + 0x70], rdx
    0x5626f5a | 48 89 5c 24 78                     | mov qword ptr [rsp + 0x78], rbx
    0x5626f5f | 0f 28 44 24 70                     | movaps xmm0, xmmword ptr [rsp + 0x70]
    0x5626f64 | 66 0f 7f 45 a0                     | movdqa xmmword ptr [rbp - 0x60], xmm0
    0x5626f69 | 88 44 24 20                        | mov byte ptr [rsp + 0x20], al
    0x5626f6d | 4c 8d 4d a0                        | lea r9, [rbp - 0x60]
    0x5626f71 | 4c 8d 45 80                        | lea r8, [rbp - 0x80]
    0x5626f75 | 48 8d 55 30                        | lea rdx, [rbp + 0x30]
    0x5626f79 | 41 ff d2                           | call r10
    0x5626f7c | 48 8b f0                           | mov rsi, rax
    0x5626f7f | b9 38 00 00 00                     | mov ecx, 0x38
    0x5626f84 | e8 27 d1 c8 fe                     | call 0x42b40b0
    0x5626f89 | 48 8b d8                           | mov rbx, rax
    0x5626f8c | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5626f91 | 48 85 c0                           | test rax, rax
    0x5626f94 | 74 2c                              | je 0x5626fc2
    0x5626f96 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5626f99 | 0f 11 00                           | movups xmmword ptr [rax], xmm0
    0x5626f9c | c7 40 08 01 00 00 00               | mov dword ptr [rax + 0x8], 0x1
    0x5626fa3 | c7 40 0c 01 00 00 00               | mov dword ptr [rax + 0xc], 0x1
    0x5626faa | 48 8d 05 27 47 01 05               | lea rax, [rip + 0x5014727] ; [0xa63b6d8]
    0x5626fb1 | 48 89 03                           | mov qword ptr [rbx], rax
    0x5626fb4 | 48 8d 4b 10                        | lea rcx, [rbx + 0x10]
    0x5626fb8 | 48 8b d6                           | mov rdx, rsi
    0x5626fbb | e8 b0 47 47 ff                     | call 0x4a9b770
    0x5626fc0 | eb 03                              | jmp 0x5626fc5
    L_0x5626fc2:
    0x5626fc2 | 49 8b dd                           | mov rbx, r13
    L_0x5626fc5:
    0x5626fc5 | 48 8d 43 10                        | lea rax, [rbx + 0x10]
    0x5626fc9 | 48 89 44 24 38                     | mov qword ptr [rsp + 0x38], rax
    0x5626fce | 48 89 5c 24 40                     | mov qword ptr [rsp + 0x40], rbx
    0x5626fd3 | 48 8d 54 24 38                     | lea rdx, [rsp + 0x38]
    0x5626fd8 | 48 8d 8f f0 00 00 00               | lea rcx, [rdi + 0xf0]
    0x5626fdf | e8 4c f3 22 fb                     | call 0x856330 ; std::shared_ptr::_Decref
    0x5626fe4 | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x5626fe9 | 48 85 c9                           | test rcx, rcx
    0x5626fec | 74 37                              | je 0x5627025
    0x5626fee | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x5626ff3 | f0 0f c1 41 08                     | lock xadd dword ptr [rcx + 0x8], eax
    0x5626ff8 | 83 f8 01                           | cmp eax, 0x1
    0x5626ffb | 75 28                              | jne 0x5627025
    0x5626ffd | 48 8b 5c 24 40                     | mov rbx, qword ptr [rsp + 0x40]
    0x5627002 | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x5627005 | 48 8b cb                           | mov rcx, rbx
    0x5627008 | ff 10                              | call qword ptr [rax]
    0x562700a | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x562700f | f0 0f c1 43 0c                     | lock xadd dword ptr [rbx + 0xc], eax
    0x5627014 | 83 f8 01                           | cmp eax, 0x1
    0x5627017 | 75 0c                              | jne 0x5627025
    0x5627019 | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x562701e | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x5627021 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x5627024 | 90                                 | nop
    L_0x5627025:
    0x5627025 | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x5627029 | e8 d2 49 47 ff                     | call 0x4a9ba00
    0x562702e | 48 8b 9f f0 00 00 00               | mov rbx, qword ptr [rdi + 0xf0]
    0x5627035 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5627038 | f3 0f 7f 45 58                     | movdqu xmmword ptr [rbp + 0x58], xmm0
    0x562703d | 49 8b 4e 08                        | mov rcx, qword ptr [r14 + 0x8]
    0x5627041 | 48 85 c9                           | test rcx, rcx
    0x5627044 | 74 08                              | je 0x562704e
    0x5627046 | f0 ff 41 08                        | lock inc dword ptr [rcx + 0x8]
    0x562704a | 49 8b 4e 08                        | mov rcx, qword ptr [r14 + 0x8]
    L_0x562704e:
    0x562704e | 49 8b 06                           | mov rax, qword ptr [r14]
    0x5627051 | 48 89 45 58                        | mov qword ptr [rbp + 0x58], rax
    0x5627055 | 48 89 4d 60                        | mov qword ptr [rbp + 0x60], rcx
    0x5627059 | f3 0f 7f 45 68                     | movdqu xmmword ptr [rbp + 0x68], xmm0
    0x562705e | 49 8b 4f 08                        | mov rcx, qword ptr [r15 + 0x8]
    0x5627062 | 48 85 c9                           | test rcx, rcx
    0x5627065 | 74 08                              | je 0x562706f
    0x5627067 | f0 ff 41 08                        | lock inc dword ptr [rcx + 0x8]
    0x562706b | 49 8b 4f 08                        | mov rcx, qword ptr [r15 + 0x8]
    L_0x562706f:
    0x562706f | 49 8b 07                           | mov rax, qword ptr [r15]
    0x5627072 | 48 89 45 68                        | mov qword ptr [rbp + 0x68], rax
    0x5627076 | 48 89 4d 70                        | mov qword ptr [rbp + 0x70], rcx
    0x562707a | 48 8b d7                           | mov rdx, rdi
    0x562707d | 48 8d 4d 78                        | lea rcx, [rbp + 0x78]
    0x5627081 | e8 6a 93 ec ff                     | call 0x54f03f0
    0x5627086 | 0f 10 45 80                        | movups xmm0, xmmword ptr [rbp - 0x80]
    0x562708a | 0f 11 85 78 01 00 00               | movups xmmword ptr [rbp + 0x178], xmm0
    0x5627091 | f2 0f 10 4d 90                     | movsd xmm1, qword ptr [rbp - 0x70]
    0x5627096 | f2 0f 11 8d 88 01 00 00            | movsd qword ptr [rbp + 0x188], xmm1
    0x562709e | 4c 89 a5 90 01 00 00               | mov qword ptr [rbp + 0x190], r12
    0x56270a5 | 48 8d 45 58                        | lea rax, [rbp + 0x58]
    0x56270a9 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x56270ae | 4c 89 6c 24 60                     | mov qword ptr [rsp + 0x60], r13
    0x56270b3 | ba 08 00 00 00                     | mov edx, 0x8
    0x56270b8 | b9 40 01 00 00                     | mov ecx, 0x140
    0x56270bd | e8 fe d5 c8 fe                     | call 0x42b46c0
    0x56270c2 | 48 89 44 24 48                     | mov qword ptr [rsp + 0x48], rax
    0x56270c7 | 48 c7 44 24 50 40 01 00 00         | mov qword ptr [rsp + 0x50], 0x140
    0x56270d0 | 48 c7 44 24 58 08 00 00 00         | mov qword ptr [rsp + 0x58], 0x8
    0x56270d9 | 48 8d 55 58                        | lea rdx, [rbp + 0x58]
    0x56270dd | 48 8b c8                           | mov rcx, rax
    0x56270e0 | e8 3b 58 ff ff                     | call 0x561c920
    0x56270e5 | 48 8d 05 34 46 01 05               | lea rax, [rip + 0x5014634] ; [0xa63b720]
    0x56270ec | 48 83 c8 04                        | or rax, 0x4
    0x56270f0 | 48 83 e0 fd                        | and rax, -0x3
    0x56270f4 | 48 89 44 24 60                     | mov qword ptr [rsp + 0x60], rax
    0x56270f9 | 48 8d 4d 58                        | lea rcx, [rbp + 0x58]
    0x56270fd | e8 be 5a ff ff                     | call 0x561cbc0 ; std::shared_ptr::_Decref
    0x5627102 | 48 8d 54 24 48                     | lea rdx, [rsp + 0x48]
    0x5627107 | 48 8b cb                           | mov rcx, rbx
    0x562710a | e8 11 62 47 ff                     | call 0x4a9d320
    0x562710f | 90                                 | nop
    0x5627110 | 45 33 c0                           | xor r8d, r8d
    0x5627113 | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x5627117 | 48 8d 4d b0                        | lea rcx, [rbp - 0x50]
    0x562711b | e8 30 0d f1 fd                     | call 0x3537e50
    0x5627120 | 90                                 | nop
    0x5627121 | 48 8b 8d d0 01 00 00               | mov rcx, qword ptr [rbp + 0x1d0]
    0x5627128 | 48 33 cc                           | xor rcx, rsp
    0x562712b | e8 60 db 4f 03                     | call 0x8b24c90 ; __security_check_cookie
    0x5627130 | 48 8b 9c 24 38 03 00 00            | mov rbx, qword ptr [rsp + 0x338]
    0x5627138 | 48 81 c4 e0 02 00 00               | add rsp, 0x2e0
    0x562713f | 41 5f                              | pop r15
    0x5627141 | 41 5e                              | pop r14
    0x5627143 | 41 5d                              | pop r13
    0x5627145 | 41 5c                              | pop r12
    0x5627147 | 5f                                 | pop rdi
    0x5627148 | 5e                                 | pop rsi
    0x5627149 | 5d                                 | pop rbp
    0x562714a | c3                                 | ret
    L_0x562714b:
    0x562714b | 48 8d 0d de 4c 8c 09               | lea rcx, [rip + 0x98c4cde] ; [0xeeebe30]
    0x5627152 | e8 89 a1 9d fa                     | call 0x12e0
    0x5627157 | 83 3d d2 4c 8c 09 ff               | cmp dword ptr [rip + 0x98c4cd2], -0x1 ; [0xeeebe30]
    0x562715e | 0f 85 ef fc ff ff                  | jne 0x5626e53
    0x5627164 | 48 8d 05 07 c1 01 05               | lea rax, [rip + 0x501c107] ; "readChunk_async"
    0x562716b | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5627170 | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x5627175 | 48 81 ea 52 7e 00 00               | sub rdx, 0x7e52
    0x562717c | 48 8d 05 8f c5 8d 04               | lea rax, [rip + 0x48dc58f] ; "Render"
    0x5627183 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5627188 | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x562718d | 48 81 e9 da 09 0b 00               | sub rcx, 0xb09da
    0x5627194 | 41 b1 ff                           | mov r9b, 0xff
    0x5627197 | 41 b8 ff ff ff ff                  | mov r8d, 0xffffffff
    0x562719d | e8 ce 04 f1 fd                     | call 0x3537670
    0x56271a2 | 48 89 05 7f 4c 8c 09               | mov qword ptr [rip + 0x98c4c7f], rax ; [0xeeebe28]
    0x56271a9 | 48 8d 0d 80 4c 8c 09               | lea rcx, [rip + 0x98c4c80] ; [0xeeebe30]
    0x56271b0 | e8 fb a1 9d fa                     | call 0x13b0
    0x56271b5 | e9 99 fc ff ff                     | jmp 0x5626e53
  
  === [Sub-Rotina Chamada: 0x5625d30..0x562638c via call @0x561f0e5 (Direct Engine Sub-Call)] ===
    // Flags: FFlagSmoothClusterChunkGenMoveVoxelBoxes(true)
    struct SubObj_0x5625d30 {
      /* +0x248 */ uint8_t u8_248;
    };
    
    auto SubObj_0x5625d30::func_0x5625d30(SubObj_0x5625d30* this, void* param_2) {
      uint64_t local_0x30 = this;
    
      if (global_0xeeebe20 > (__readgsqword(0x58)->ptr_0[global_0xefa2978 * 8])[40]) {
        call_0x12e0(&sym_0xeeebe20);
    
        if (global_0xeeebe20 == -1) {
          local_0x30 = "Render";
          global_0xeeebe18 = call_0x3537670("Render", "readChunk", -1, 255);
          call_0x13b0(&sym_0xeeebe20);
        }
      }
    
      uint64_t local_0x130 = 0;
      uint64_t local_0x20 = 0;
      auto local_0x138 = 0;
      auto local_0x140 = 0;
      auto local_0x148 = 0;
      auto local_0x150 = global_0x9e28450;
      auto local_0x154 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x4);
      auto local_0x158 = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0x8);
      auto local_0x15c = *(uint32_t*)((uint8_t*)&global_0x9e28450 + 0xc);
      auto local_0x160 = 0;
      auto local_0x168 = 0;
      auto local_0x170 = 0;
      auto local_0x178 = 0;
      auto local_0x180 = 0;
      auto local_0x188 = 0;
      auto local_0x190 = 0;
      auto local_0x198 = 0;
      auto local_0x1a0 = 0;
      call_0x35368e0(&local_0x130, global_0xeeebe18, -1, 0, 0);
      uint64_t local_0x68;
      call_0x4a13c80(param_2 + 0x10, &local_0x68, ((param_2->ptr_c0->u8_15 != 0 ? 3 : (param_2->ptr_c0->s32_14 != 0) + 1) + 2) << param_2->u8_d);
      local_0x20 = 1;
      uint64_t local_0x1d0;
      param_2->ptr_c0->vfunc_0x20(param_2->ptr_c0, &local_0x1d0, &local_0x68, param_2->u8_d, 1, 2);
      uint64_t local_0x1e8;
      uint64_t local_0x1e0;
      uint64_t local_0x1f0;
    
      if (local_0x1e8 == 0) {
        this->u8_248 = 0;
    
        if (local_0x1e0 != &local_0x1f0) {
          call_0x42b4120(local_0x1e0);
        }
    
        call_0x3537e50(&local_0x130, -1, 0);
      } else {
        uint64_t local_0x230 = 0;
        int32_t local_0x250;
        call_0x4a12180(&local_0x250);
        void* local_0x2b0 = 0;
        uint64_t local_0x2b8 = 2139095039;
        uint64_t local_0x2d0 = 0;
        uint64_t local_0x2e0 = 0;
        uint64_t local_0x2f0;
        VCRUNTIME140!memset(&local_0x2f0, 0, 384);
        call_0x561b890(&local_0x2f0, 3, &sym_0x4e465b0);
        uint64_t local_0x260;
    
        if (FFlagSmoothClusterChunkGenMoveVoxelBoxes) { // current: true
          call_0xaa4a70(&local_0x260, &local_0x1e0);
        } else {
          call_0xd7ea20(&local_0x260, &local_0x1e0);
        }
    
        auto ret_0x4a546c0_12 = call_0x4a546c0(param_2->ptr_c0);
        uint64_t local_0x120 = param_2->f64_20;
        float v1 = (float)param_2->u64_10 * (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12);
        float v2 = (float)((uint64_t)param_2->u64_18 >> 32) * (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12);
        uint64_t local_0x5c = v2;
        float local_0x60 = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)local_0x120;
        float local_0x64 = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)((uint64_t)local_0x120 >> 32);
        int32_t local_0x58 = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)param_2->u64_18;
        local_0x2b8 = v1;
        uint8_t v3 = 4;
    
        if (param_2->ptr_c0->u8_15 != 0) {
          v3 = param_2->u8_c;
        }
    
        uint64_t local_0x1b0;
        auto ret_0x56210c0_13 = call_0x56210c0(&local_0x1b0, &local_0x68, v3, ret_0x4a546c0_12);
        local_0x2d0 = ret_0x56210c0_13->ptr_0;
        local_0x2e0 = ret_0x56210c0_13->u64_10;
    
        if (param_2->ptr_c0->u8_15 == 0 && param_2->u8_c + 1 < 5) {
          uint64_t local_0x318;
          uint8_t* i_ebx = &local_0x318;
          int32_t i_edi = 0;
          float local_0x118 = param_2->u64_18;
          float local_0x110 = param_2->u64_10;
          float local_0x114 = param_2->s32_14;
          int32_t local_0x28 = 2;
          int64_t local_0x2a8 = 0;
          uint64_t local_0x6c;
          float local_0x238 = local_0x6c;
          float local_0x2c0 = local_0x58;
          uint64_t local_0x74;
          float local_0x240 = local_0x74;
          int32_t local_0x248 = 0;
          float local_0x2ac = 0.0;
          float local_0x234 = local_0x68;
          float local_0x2b4 = 0.0;
          uint64_t local_0x70;
          float local_0x23c = local_0x70;
          uint64_t local_0x54;
          float local_0x2bc = local_0x54;
          uint64_t local_0x78;
          double local_0x244 = local_0x78;
          float local_0x2c4 = local_0x5c;
          double local_0x2c8 = local_0x60;
          float local_0x2cc = *(uint32_t*)((uint8_t*)&global_0xa63b7a0 + 0xc);
          float local_0x2d4 = ret_0x56210c0_13->s32_4;
          float local_0x2d8 = ret_0x56210c0_13->u64_8;
          float local_0x2dc = ret_0x56210c0_13->s32_c;
          float local_0x2e4 = ret_0x56210c0_13->s32_14;
          float local_0x2e8 = ret_0x56210c0_13->u64_18;
          float local_0x2ec = ret_0x56210c0_13->s32_1c;
          float local_0x4c = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)((uint64_t)local_0x120 >> 32);
          int64_t local_0x470 = 0;
          local_0x250 = local_0x1d0;
          uint64_t local_0x1d4;
          int32_t local_0x254 = local_0x1d4;
          uint64_t local_0x1d8;
          int32_t local_0x258 = local_0x1d8;
          uint64_t local_0x1dc;
          int32_t local_0x25c = local_0x1dc;
          uint64_t local_0x220;
          int32_t local_0x2a0 = local_0x220;
          float local_0x11c = param_2->s32_1c;
          float local_0x40 = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)param_2->u64_18;
          float local_0x38 = (float)param_2->u64_10 * (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12);
          float local_0x3c = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)((uint64_t)param_2->u64_10 >> 32);
          float local_0x44 = v2;
          float local_0x48 = (float)((int32_t)4 >> (uint8_t)ret_0x4a546c0_12) * (float)local_0x120;
          do { // L_0x56261a0
            uint64_t local_0x80;
            call_0x5626390(&local_0x80, param_2, (uint8_t)i_edi);
            uint64_t local_0x100;
            uint64_t local_0xb0;
    
            if (local_0x100 != 0) {
              i_ebx->field_m0x28 = local_0x80;
              uint64_t local_0x84;
              memcpy(&i_ebx->field_m0x24, &local_0x84, 16);
              uint64_t local_0x94;
              i_ebx->field_m0x14 = local_0x94;
              uint64_t local_0xa0;
              i_ebx->field_m0x8 = local_0xa0;
              uint64_t local_0xa4;
              i_ebx->field_m0x4 = local_0xa4;
              uint64_t local_0xa8;
              i_ebx->s32_0 = local_0xa8;
              uint64_t local_0xac;
              i_ebx->s32_4 = local_0xac;
    
              if (FFlagSmoothClusterChunkGenMoveVoxelBoxes) { // current: true
                call_0xaa4a70(i_ebx + 8, &local_0xb0);
              } else {
                call_0xd7ea20(i_ebx + 8, &local_0xb0);
              }
    
              uint64_t local_0xf0;
              i_ebx->s32_48 = local_0xf0;
              uint64_t local_0xf8;
              i_ebx->u8_50 = local_0xf8;
            }
    
            uint64_t local_0xc0;
    
            if (local_0x100 != 0 && local_0xb0 != &local_0xc0) {
              call_0x42b4120(local_0xb0);
            }
    
            i_edi++;
            i_ebx += 0x80;
          } while (i_edi < 3); // loop -> L_0x56261a0
        }
    
        call_0x54f0680(this, &local_0x230);
        this->u8_248 = 1;
        call_0x8b247fc(&local_0x2f0, 128, 3, &sym_0x4e465b0);
    
        if (local_0x2b0 != 0) {
          int32_t atomic_20 = atomic_fetch_sub(&local_0x2b0->u64_8, 1);
    
          if (atomic_20 == 1) {
            local_0x2b0->vfunc_0x0(local_0x2b0);
            int32_t atomic_22 = atomic_fetch_sub(&local_0x2b0->s32_c, 1);
    
            if (atomic_22 == 1) {
              local_0x2b0->vfunc_0x8(local_0x2b0);
            }
          }
        }
    
        uint64_t local_0x270;
    
        if (local_0x260 != &local_0x270) {
          call_0x42b4120(local_0x260);
        }
    
        if (local_0x1e0 != &local_0x1f0) {
          call_0x42b4120(local_0x1e0);
        }
    
        call_0x3537e50(&local_0x130, -1, 0);
      }
    
      return this;
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x5625d30..0x562638c)] ===
    0x5625d30 | 48 8b c4                           | mov rax, rsp
    0x5625d33 | 48 89 58 18                        | mov qword ptr [rax + 0x18], rbx
    0x5625d37 | 48 89 70 20                        | mov qword ptr [rax + 0x20], rsi
    0x5625d3b | 55                                 | push rbp
    0x5625d3c | 57                                 | push rdi
    0x5625d3d | 41 56                              | push r14
    0x5625d3f | 48 8d a8 38 fc ff ff               | lea rbp, [rax - 0x3c8]
    0x5625d46 | 48 81 ec b0 04 00 00               | sub rsp, 0x4b0
    0x5625d4d | 0f 29 70 d8                        | movaps xmmword ptr [rax - 0x28], xmm6
    0x5625d51 | 0f 29 78 c8                        | movaps xmmword ptr [rax - 0x38], xmm7
    0x5625d55 | 48 8b 05 4c a5 ad 08               | mov rax, qword ptr [rip + 0x8ada54c] ; __security_cookie (0xe1002a8)
    0x5625d5c | 48 33 c4                           | xor rax, rsp
    0x5625d5f | 48 89 85 80 03 00 00               | mov qword ptr [rbp + 0x380], rax
    0x5625d66 | 48 8b f2                           | mov rsi, rdx
    0x5625d69 | 4c 8b f1                           | mov r14, rcx
    0x5625d6c | 48 89 4c 24 30                     | mov qword ptr [rsp + 0x30], rcx
    0x5625d71 | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x5625d7a | 8b 05 f8 cb 97 09                  | mov eax, dword ptr [rip + 0x997cbf8] ; [0xefa2978]
    0x5625d80 | ba 28 00 00 00                     | mov edx, 0x28
    0x5625d85 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x5625d89 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x5625d8c | 39 05 8e 60 8c 09                  | cmp dword ptr [rip + 0x98c608e], eax ; [0xeeebe20]
    0x5625d92 | 0f 8f 85 05 00 00                  | jg 0x562631d
    L_0x5625d98:
    0x5625d98 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5625d9b | 66 0f 7f 45 30                     | movdqa xmmword ptr [rbp + 0x30], xmm0
    0x5625da0 | 0f 57 c9                           | xorps xmm1, xmm1
    0x5625da3 | 66 0f 7f 4d 40                     | movdqa xmmword ptr [rbp + 0x40], xmm1
    0x5625da8 | 66 0f 6f 05 a0 26 80 04            | movdqa xmm0, xmmword ptr [rip + 0x48026a0] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x5625db0 | 66 0f 7f 45 50                     | movdqa xmmword ptr [rbp + 0x50], xmm0
    0x5625db5 | 66 0f 7f 4d 60                     | movdqa xmmword ptr [rbp + 0x60], xmm1
    0x5625dba | 33 ff                              | xor edi, edi
    0x5625dbc | 48 89 7d 70                        | mov qword ptr [rbp + 0x70], rdi
    0x5625dc0 | 48 89 7d 78                        | mov qword ptr [rbp + 0x78], rdi
    0x5625dc4 | 48 89 bd 80 00 00 00               | mov qword ptr [rbp + 0x80], rdi
    0x5625dcb | 48 89 bd 88 00 00 00               | mov qword ptr [rbp + 0x88], rdi
    0x5625dd2 | 89 bd 90 00 00 00                  | mov dword ptr [rbp + 0x90], edi
    0x5625dd8 | 48 89 bd 98 00 00 00               | mov qword ptr [rbp + 0x98], rdi
    0x5625ddf | 48 89 bd a0 00 00 00               | mov qword ptr [rbp + 0xa0], rdi
    0x5625de6 | 40 88 7c 24 20                     | mov byte ptr [rsp + 0x20], dil
    0x5625deb | 45 33 c9                           | xor r9d, r9d
    0x5625dee | 4c 8d 47 ff                        | lea r8, [rdi - 0x1]
    0x5625df2 | 48 8b 15 1f 60 8c 09               | mov rdx, qword ptr [rip + 0x98c601f] ; [0xeeebe18]
    0x5625df9 | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x5625dfd | e8 de 0a f1 fd                     | call 0x35368e0
    0x5625e02 | 90                                 | nop
    0x5625e03 | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x5625e0a | 40 38 78 15                        | cmp byte ptr [rax + 0x15], dil
    0x5625e0e | 74 06                              | je 0x5625e16
    0x5625e10 | 44 8d 47 03                        | lea r8d, [rdi + 0x3]
    0x5625e14 | eb 0e                              | jmp 0x5625e24
    L_0x5625e16:
    0x5625e16 | 44 8b c7                           | mov r8d, edi
    0x5625e19 | 40 38 78 14                        | cmp byte ptr [rax + 0x14], dil
    0x5625e1d | 41 0f 95 c0                        | setne r8b
    0x5625e21 | 41 ff c0                           | inc r8d
    L_0x5625e24:
    0x5625e24 | 41 83 c0 02                        | add r8d, 0x2
    0x5625e28 | 0f b6 4e 0d                        | movzx ecx, byte ptr [rsi + 0xd]
    0x5625e2c | 41 d3 e0                           | shl r8d, cl
    0x5625e2f | 48 8d 54 24 68                     | lea rdx, [rsp + 0x68]
    0x5625e34 | 48 8d 4e 10                        | lea rcx, [rsi + 0x10]
    0x5625e38 | e8 43 de 3e ff                     | call 0x4a13c80
    0x5625e3d | 48 8b 8e c0 00 00 00               | mov rcx, qword ptr [rsi + 0xc0]
    0x5625e44 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x5625e47 | 44 0f b6 4e 0d                     | movzx r9d, byte ptr [rsi + 0xd]
    0x5625e4c | c7 44 24 28 02 00 00 00            | mov dword ptr [rsp + 0x28], 0x2
    0x5625e54 | c7 44 24 20 01 00 00 00            | mov dword ptr [rsp + 0x20], 0x1
    0x5625e5c | 4c 8d 44 24 68                     | lea r8, [rsp + 0x68]
    0x5625e61 | 48 8d 95 d0 00 00 00               | lea rdx, [rbp + 0xd0]
    0x5625e68 | ff 50 20                           | call qword ptr [rax + 0x20]
    0x5625e6b | 90                                 | nop
    0x5625e6c | 83 bd e8 00 00 00 00               | cmp dword ptr [rbp + 0xe8], 0x0
    0x5625e73 | 75 37                              | jne 0x5625eac
    0x5625e75 | 41 c6 86 48 02 00 00 00            | mov byte ptr [r14 + 0x248], 0x0
    0x5625e7d | 48 8d 85 f0 00 00 00               | lea rax, [rbp + 0xf0]
    0x5625e84 | 48 8b 8d e0 00 00 00               | mov rcx, qword ptr [rbp + 0xe0]
    0x5625e8b | 48 3b c8                           | cmp rcx, rax
    0x5625e8e | 74 06                              | je 0x5625e96
    0x5625e90 | e8 8b e2 c8 fe                     | call 0x42b4120
    0x5625e95 | 90                                 | nop
    L_0x5625e96:
    0x5625e96 | 45 33 c0                           | xor r8d, r8d
    0x5625e99 | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x5625e9d | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x5625ea1 | e8 aa 1f f1 fd                     | call 0x3537e50
    0x5625ea6 | 90                                 | nop
    0x5625ea7 | e9 3d 04 00 00                     | jmp 0x56262e9
    L_0x5625eac:
    0x5625eac | 33 c0                              | xor eax, eax
    0x5625eae | 48 89 85 30 01 00 00               | mov qword ptr [rbp + 0x130], rax
    0x5625eb5 | 48 89 bd 38 01 00 00               | mov qword ptr [rbp + 0x138], rdi
    0x5625ebc | 48 89 bd 40 01 00 00               | mov qword ptr [rbp + 0x140], rdi
    0x5625ec3 | 89 bd 48 01 00 00                  | mov dword ptr [rbp + 0x148], edi
    0x5625ec9 | 48 8d 8d 50 01 00 00               | lea rcx, [rbp + 0x150]
    0x5625ed0 | e8 ab c2 3e ff                     | call 0x4a12180
    0x5625ed5 | 90                                 | nop
    0x5625ed6 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5625ed9 | 0f 11 85 a8 01 00 00               | movups xmmword ptr [rbp + 0x1a8], xmm0
    0x5625ee0 | 48 89 bd a8 01 00 00               | mov qword ptr [rbp + 0x1a8], rdi
    0x5625ee7 | 48 89 bd b0 01 00 00               | mov qword ptr [rbp + 0x1b0], rdi
    0x5625eee | c7 85 b8 01 00 00 ff ff 7f 7f      | mov dword ptr [rbp + 0x1b8], 0x7f7fffff
    0x5625ef8 | c7 85 bc 01 00 00 ff ff 7f 7f      | mov dword ptr [rbp + 0x1bc], 0x7f7fffff
    0x5625f02 | 0f 28 0d 97 58 01 05               | movaps xmm1, xmmword ptr [rip + 0x5015897] ; {0xff7fffff7f7fffff, 0xff7fffffff7fffff} [0xa63b7a0]
    0x5625f09 | 0f 29 8d c0 01 00 00               | movaps xmmword ptr [rbp + 0x1c0], xmm1
    0x5625f10 | 0f 29 85 d0 01 00 00               | movaps xmmword ptr [rbp + 0x1d0], xmm0
    0x5625f17 | 0f 57 c9                           | xorps xmm1, xmm1
    0x5625f1a | 0f 29 8d e0 01 00 00               | movaps xmmword ptr [rbp + 0x1e0], xmm1
    0x5625f21 | 33 d2                              | xor edx, edx
    0x5625f23 | 41 b8 80 01 00 00                  | mov r8d, 0x180
    0x5625f29 | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x5625f30 | e8 f1 06 50 03                     | call 0x8b26626 ; VCRUNTIME140!memset
    0x5625f35 | 4c 8d 05 74 06 82 ff               | lea r8, [rip - 0x7df98c] ; [0x4e465b0]
    0x5625f3c | ba 03 00 00 00                     | mov edx, 0x3
    0x5625f41 | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x5625f48 | e8 43 59 ff ff                     | call 0x561b890
    0x5625f4d | 48 89 bd 70 03 00 00               | mov qword ptr [rbp + 0x370], rdi
    0x5625f54 | 0f 10 44 24 68                     | movups xmm0, xmmword ptr [rsp + 0x68]
    0x5625f59 | 0f 11 85 34 01 00 00               | movups xmmword ptr [rbp + 0x134], xmm0
    0x5625f60 | f2 0f 10 4c 24 78                  | movsd xmm1, qword ptr [rsp + 0x78]
    0x5625f66 | f2 0f 11 8d 44 01 00 00            | movsd qword ptr [rbp + 0x144], xmm1
    0x5625f6e | 8b 85 d0 00 00 00                  | mov eax, dword ptr [rbp + 0xd0]
    0x5625f74 | 48 8d 95 e0 00 00 00               | lea rdx, [rbp + 0xe0]
    0x5625f7b | 48 8d 8d 60 01 00 00               | lea rcx, [rbp + 0x160]
    0x5625f82 | 89 85 50 01 00 00                  | mov dword ptr [rbp + 0x150], eax
    0x5625f88 | 8b 85 d4 00 00 00                  | mov eax, dword ptr [rbp + 0xd4]
    0x5625f8e | 89 85 54 01 00 00                  | mov dword ptr [rbp + 0x154], eax
    0x5625f94 | 8b 85 d8 00 00 00                  | mov eax, dword ptr [rbp + 0xd8]
    0x5625f9a | 89 85 58 01 00 00                  | mov dword ptr [rbp + 0x158], eax
    0x5625fa0 | 8b 85 dc 00 00 00                  | mov eax, dword ptr [rbp + 0xdc]
    0x5625fa6 | 89 85 5c 01 00 00                  | mov dword ptr [rbp + 0x15c], eax
    0x5625fac | 80 3d 15 cc a6 08 00               | cmp byte ptr [rip + 0x8a6cc15], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x5625fb3 | 74 07                              | je 0x5625fbc
    0x5625fb5 | e8 b6 ea 47 fb                     | call 0xaa4a70
    0x5625fba | eb 05                              | jmp 0x5625fc1
    L_0x5625fbc:
    0x5625fbc | e8 5f 8a 75 fb                     | call 0xd7ea20
    L_0x5625fc1:
    0x5625fc1 | 8b 85 20 01 00 00                  | mov eax, dword ptr [rbp + 0x120]
    0x5625fc7 | 89 85 a0 01 00 00                  | mov dword ptr [rbp + 0x1a0], eax
    0x5625fcd | 48 8b 8e c0 00 00 00               | mov rcx, qword ptr [rsi + 0xc0]
    0x5625fd4 | e8 e7 e6 42 ff                     | call 0x4a546c0
    0x5625fd9 | 44 8b c8                           | mov r9d, eax
    0x5625fdc | 0f 10 7e 10                        | movups xmm7, xmmword ptr [rsi + 0x10]
    0x5625fe0 | 0f 29 7d 10                        | movaps xmmword ptr [rbp + 0x10], xmm7
    0x5625fe4 | f2 0f 10 46 20                     | movsd xmm0, qword ptr [rsi + 0x20]
    0x5625fe9 | f2 0f 11 45 20                     | movsd qword ptr [rbp + 0x20], xmm0
    0x5625fee | 8b c8                              | mov ecx, eax
    0x5625ff0 | ba 04 00 00 00                     | mov edx, 0x4
    0x5625ff5 | d3 fa                              | sar edx, cl
    0x5625ff7 | 48 8b 4d 20                        | mov rcx, qword ptr [rbp + 0x20]
    0x5625ffb | 48 c1 e9 20                        | shr rcx, 0x20
    0x5625fff | 66 0f 6e c1                        | movd xmm0, ecx
    0x5626003 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x5626006 | 66 0f 6e 4d 20                     | movd xmm1, dword ptr [rbp + 0x20]
    0x562600b | 0f 5b c9                           | cvtdq2ps xmm1, xmm1
    0x562600e | 66 0f 6e ea                        | movd xmm5, edx
    0x5626012 | 0f 5b ed                           | cvtdq2ps xmm5, xmm5
    0x5626015 | 0f 28 d5                           | movaps xmm2, xmm5
    0x5626018 | f3 0f 59 d0                        | mulss xmm2, xmm0
    0x562601c | 0f 28 f5                           | movaps xmm6, xmm5
    0x562601f | f3 0f 59 f1                        | mulss xmm6, xmm1
    0x5626023 | 66 0f 6f c7                        | movdqa xmm0, xmm7
    0x5626027 | 66 0f 73 d8 08                     | psrldq xmm0, 0x8
    0x562602c | 66 48 0f 7e c0                     | movq rax, xmm0
    0x5626031 | 48 c1 e8 20                        | shr rax, 0x20
    0x5626035 | 66 0f 6e e0                        | movd xmm4, eax
    0x5626039 | 0f 5b e4                           | cvtdq2ps xmm4, xmm4
    0x562603c | f3 0f 59 e5                        | mulss xmm4, xmm5
    0x5626040 | f3 0f 11 54 24 4c                  | movss dword ptr [rsp + 0x4c], xmm2
    0x5626046 | 66 0f 6f c7                        | movdqa xmm0, xmm7
    0x562604a | 66 0f 73 d8 08                     | psrldq xmm0, 0x8
    0x562604f | 66 0f 7e c0                        | movd eax, xmm0
    0x5626053 | 66 0f 6e c8                        | movd xmm1, eax
    0x5626057 | 0f 5b c9                           | cvtdq2ps xmm1, xmm1
    0x562605a | 66 48 0f 7e f8                     | movq rax, xmm7
    0x562605f | 48 c1 e8 20                        | shr rax, 0x20
    0x5626063 | 66 0f 6e c0                        | movd xmm0, eax
    0x5626067 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x562606a | 0f 28 dd                           | movaps xmm3, xmm5
    0x562606d | f3 0f 59 d9                        | mulss xmm3, xmm1
    0x5626071 | 0f 28 d5                           | movaps xmm2, xmm5
    0x5626074 | f3 0f 59 d0                        | mulss xmm2, xmm0
    0x5626078 | 66 0f 7e f8                        | movd eax, xmm7
    0x562607c | 66 0f 6e c0                        | movd xmm0, eax
    0x5626080 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x5626083 | f3 0f 59 c5                        | mulss xmm0, xmm5
    0x5626087 | f3 0f 11 5c 24 40                  | movss dword ptr [rsp + 0x40], xmm3
    0x562608d | 0f 14 c2                           | unpcklps xmm0, xmm2
    0x5626090 | f2 0f 11 44 24 38                  | movsd qword ptr [rsp + 0x38], xmm0
    0x5626096 | 0f 28 c8                           | movaps xmm1, xmm0
    0x5626099 | 8b 44 24 40                        | mov eax, dword ptr [rsp + 0x40]
    0x562609d | 89 44 24 58                        | mov dword ptr [rsp + 0x58], eax
    0x56260a1 | 0f 28 c4                           | movaps xmm0, xmm4
    0x56260a4 | 0f 14 c6                           | unpcklps xmm0, xmm6
    0x56260a7 | f2 0f 11 44 24 44                  | movsd qword ptr [rsp + 0x44], xmm0
    0x56260ad | f2 0f 11 44 24 5c                  | movsd qword ptr [rsp + 0x5c], xmm0
    0x56260b3 | 8b 44 24 4c                        | mov eax, dword ptr [rsp + 0x4c]
    0x56260b7 | 89 44 24 64                        | mov dword ptr [rsp + 0x64], eax
    0x56260bb | 0f 10 44 24 50                     | movups xmm0, xmmword ptr [rsp + 0x50]
    0x56260c0 | f2 0f 10 c1                        | movsd xmm0, xmm1
    0x56260c4 | 0f 11 85 b8 01 00 00               | movups xmmword ptr [rbp + 0x1b8], xmm0
    0x56260cb | f2 0f 10 44 24 60                  | movsd xmm0, qword ptr [rsp + 0x60]
    0x56260d1 | f2 0f 11 85 c8 01 00 00            | movsd qword ptr [rbp + 0x1c8], xmm0
    0x56260d9 | 41 b0 04                           | mov r8b, 0x4
    0x56260dc | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x56260e3 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x56260e7 | 74 05                              | je 0x56260ee
    0x56260e9 | 44 0f b6 46 0c                     | movzx r8d, byte ptr [rsi + 0xc]
    L_0x56260ee:
    0x56260ee | 48 8d 54 24 68                     | lea rdx, [rsp + 0x68]
    0x56260f3 | 48 8d 8d b0 00 00 00               | lea rcx, [rbp + 0xb0]
    0x56260fa | e8 c1 af ff ff                     | call 0x56210c0
    0x56260ff | 0f 10 10                           | movups xmm2, xmmword ptr [rax]
    0x5626102 | 0f 10 58 10                        | movups xmm3, xmmword ptr [rax + 0x10]
    0x5626106 | f3 0f 11 95 d0 01 00 00            | movss dword ptr [rbp + 0x1d0], xmm2
    0x562610e | 0f 28 c2                           | movaps xmm0, xmm2
    0x5626111 | 0f c6 c2 55                        | shufps xmm0, xmm2, 0x55
    0x5626115 | f3 0f 11 85 d4 01 00 00            | movss dword ptr [rbp + 0x1d4], xmm0
    0x562611d | 0f 28 ca                           | movaps xmm1, xmm2
    0x5626120 | 0f c6 ca aa                        | shufps xmm1, xmm2, 0xaa
    0x5626124 | f3 0f 11 8d d8 01 00 00            | movss dword ptr [rbp + 0x1d8], xmm1
    0x562612c | 0f c6 d2 ff                        | shufps xmm2, xmm2, 0xff
    0x5626130 | f3 0f 11 95 dc 01 00 00            | movss dword ptr [rbp + 0x1dc], xmm2
    0x5626138 | f3 0f 11 9d e0 01 00 00            | movss dword ptr [rbp + 0x1e0], xmm3
    0x5626140 | 0f 28 c3                           | movaps xmm0, xmm3
    0x5626143 | 0f c6 c3 55                        | shufps xmm0, xmm3, 0x55
    0x5626147 | f3 0f 11 85 e4 01 00 00            | movss dword ptr [rbp + 0x1e4], xmm0
    0x562614f | 0f 28 cb                           | movaps xmm1, xmm3
    0x5626152 | 0f c6 cb aa                        | shufps xmm1, xmm3, 0xaa
    0x5626156 | f3 0f 11 8d e8 01 00 00            | movss dword ptr [rbp + 0x1e8], xmm1
    0x562615e | 0f c6 db ff                        | shufps xmm3, xmm3, 0xff
    0x5626162 | f3 0f 11 9d ec 01 00 00            | movss dword ptr [rbp + 0x1ec], xmm3
    0x562616a | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x5626171 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x5626175 | 0f 85 bd 00 00 00                  | jne 0x5626238
    0x562617b | 0f b6 46 0c                        | movzx eax, byte ptr [rsi + 0xc]
    0x562617f | ff c0                              | inc eax
    0x5626181 | 83 f8 05                           | cmp eax, 0x5
    0x5626184 | 0f 83 ae 00 00 00                  | jae 0x5626238
    0x562618a | 48 8d 9d 18 02 00 00               | lea rbx, [rbp + 0x218]
    0x5626191 | 0f 1f 40 00                        | nop
    0x5626195 | 66 66 66 0f 1f 84 00 00 00 00 00   | nop
    L_0x56261a0:
    0x56261a0 | 44 0f b6 c7                        | movzx r8d, dil
    0x56261a4 | 48 8b d6                           | mov rdx, rsi
    0x56261a7 | 48 8d 4d 80                        | lea rcx, [rbp - 0x80]
    0x56261ab | e8 e0 01 00 00                     | call 0x5626390
    0x56261b0 | 90                                 | nop
    0x56261b1 | 80 7d 00 00                        | cmp byte ptr [rbp], 0x0
    0x56261b5 | 74 5a                              | je 0x5626211
    0x56261b7 | 48 8d 4b 08                        | lea rcx, [rbx + 0x8]
    0x56261bb | 0f b6 45 80                        | movzx eax, byte ptr [rbp - 0x80]
    0x56261bf | 0f 10 45 84                        | movups xmm0, xmmword ptr [rbp - 0x7c]
    0x56261c3 | f2 0f 10 4d 94                     | movsd xmm1, qword ptr [rbp - 0x6c]
    0x56261c8 | 48 8d 55 b0                        | lea rdx, [rbp - 0x50]
    0x56261cc | 88 43 d8                           | mov byte ptr [rbx - 0x28], al
    0x56261cf | 0f 11 43 dc                        | movups xmmword ptr [rbx - 0x24], xmm0
    0x56261d3 | 8b 45 a0                           | mov eax, dword ptr [rbp - 0x60]
    0x56261d6 | f2 0f 11 4b ec                     | movsd qword ptr [rbx - 0x14], xmm1
    0x56261db | 89 43 f8                           | mov dword ptr [rbx - 0x8], eax
    0x56261de | 8b 45 a4                           | mov eax, dword ptr [rbp - 0x5c]
    0x56261e1 | 89 43 fc                           | mov dword ptr [rbx - 0x4], eax
    0x56261e4 | 8b 45 a8                           | mov eax, dword ptr [rbp - 0x58]
    0x56261e7 | 89 03                              | mov dword ptr [rbx], eax
    0x56261e9 | 8b 45 ac                           | mov eax, dword ptr [rbp - 0x54]
    0x56261ec | 89 43 04                           | mov dword ptr [rbx + 0x4], eax
    0x56261ef | 80 3d d2 c9 a6 08 00               | cmp byte ptr [rip + 0x8a6c9d2], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x56261f6 | 74 07                              | je 0x56261ff
    0x56261f8 | e8 73 e8 47 fb                     | call 0xaa4a70
    0x56261fd | eb 05                              | jmp 0x5626204
    L_0x56261ff:
    0x56261ff | e8 1c 88 75 fb                     | call 0xd7ea20
    L_0x5626204:
    0x5626204 | 8b 45 f0                           | mov eax, dword ptr [rbp - 0x10]
    0x5626207 | 89 43 48                           | mov dword ptr [rbx + 0x48], eax
    0x562620a | 0f b6 45 f8                        | movzx eax, byte ptr [rbp - 0x8]
    0x562620e | 88 43 50                           | mov byte ptr [rbx + 0x50], al
    L_0x5626211:
    0x5626211 | 80 7d 00 00                        | cmp byte ptr [rbp], 0x0
    0x5626215 | 74 12                              | je 0x5626229
    0x5626217 | 48 8d 45 c0                        | lea rax, [rbp - 0x40]
    0x562621b | 48 8b 4d b0                        | mov rcx, qword ptr [rbp - 0x50]
    0x562621f | 48 3b c8                           | cmp rcx, rax
    0x5626222 | 74 05                              | je 0x5626229
    0x5626224 | e8 f7 de c8 fe                     | call 0x42b4120
    L_0x5626229:
    0x5626229 | ff c7                              | inc edi
    0x562622b | 48 83 eb 80                        | sub rbx, -0x80
    0x562622f | 83 ff 03                           | cmp edi, 0x3
    0x5626232 | 0f 8c 68 ff ff ff                  | jl 0x56261a0
    L_0x5626238:
    0x5626238 | 48 8d 95 30 01 00 00               | lea rdx, [rbp + 0x130]
    0x562623f | 49 8b ce                           | mov rcx, r14
    0x5626242 | e8 39 a4 ec ff                     | call 0x54f0680
    0x5626247 | 41 c6 86 48 02 00 00 01            | mov byte ptr [r14 + 0x248], 0x1
    0x562624f | 4c 8d 0d 5a 03 82 ff               | lea r9, [rip - 0x7dfca6] ; [0x4e465b0]
    0x5626256 | ba 80 00 00 00                     | mov edx, 0x80
    0x562625b | 44 8d 42 83                        | lea r8d, [rdx - 0x7d]
    0x562625f | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x5626266 | e8 91 e5 4f 03                     | call 0x8b247fc
    0x562626b | 48 8b 9d b0 01 00 00               | mov rbx, qword ptr [rbp + 0x1b0]
    0x5626272 | 48 85 db                           | test rbx, rbx
    0x5626275 | 74 2f                              | je 0x56262a6
    0x5626277 | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x562627c | f0 0f c1 43 08                     | lock xadd dword ptr [rbx + 0x8], eax
    0x5626281 | 83 f8 01                           | cmp eax, 0x1
    0x5626284 | 75 20                              | jne 0x56262a6
    0x5626286 | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x5626289 | 48 8b cb                           | mov rcx, rbx
    0x562628c | ff 10                              | call qword ptr [rax]
    0x562628e | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x5626293 | f0 0f c1 43 0c                     | lock xadd dword ptr [rbx + 0xc], eax
    0x5626298 | 83 f8 01                           | cmp eax, 0x1
    0x562629b | 75 09                              | jne 0x56262a6
    0x562629d | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x56262a0 | 48 8b cb                           | mov rcx, rbx
    0x56262a3 | ff 50 08                           | call qword ptr [rax + 0x8]
    L_0x56262a6:
    0x56262a6 | 48 8d 85 70 01 00 00               | lea rax, [rbp + 0x170]
    0x56262ad | 48 8b 8d 60 01 00 00               | mov rcx, qword ptr [rbp + 0x160]
    0x56262b4 | 48 3b c8                           | cmp rcx, rax
    0x56262b7 | 74 06                              | je 0x56262bf
    0x56262b9 | e8 62 de c8 fe                     | call 0x42b4120
    0x56262be | 90                                 | nop
    L_0x56262bf:
    0x56262bf | 48 8d 85 f0 00 00 00               | lea rax, [rbp + 0xf0]
    0x56262c6 | 48 8b 8d e0 00 00 00               | mov rcx, qword ptr [rbp + 0xe0]
    0x56262cd | 48 3b c8                           | cmp rcx, rax
    0x56262d0 | 74 06                              | je 0x56262d8
    0x56262d2 | e8 49 de c8 fe                     | call 0x42b4120
    0x56262d7 | 90                                 | nop
    L_0x56262d8:
    0x56262d8 | 45 33 c0                           | xor r8d, r8d
    0x56262db | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x56262df | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x56262e3 | e8 68 1b f1 fd                     | call 0x3537e50
    0x56262e8 | 90                                 | nop
    L_0x56262e9:
    0x56262e9 | 49 8b c6                           | mov rax, r14
    0x56262ec | 48 8b 8d 80 03 00 00               | mov rcx, qword ptr [rbp + 0x380]
    0x56262f3 | 48 33 cc                           | xor rcx, rsp
    0x56262f6 | e8 95 e9 4f 03                     | call 0x8b24c90 ; __security_check_cookie
    0x56262fb | 4c 8d 9c 24 b0 04 00 00            | lea r11, [rsp + 0x4b0]
    0x5626303 | 49 8b 5b 30                        | mov rbx, qword ptr [r11 + 0x30]
    0x5626307 | 49 8b 73 38                        | mov rsi, qword ptr [r11 + 0x38]
    0x562630b | 41 0f 28 73 f0                     | movaps xmm6, xmmword ptr [r11 - 0x10]
    0x5626310 | 41 0f 28 7b e0                     | movaps xmm7, xmmword ptr [r11 - 0x20]
    0x5626315 | 49 8b e3                           | mov rsp, r11
    0x5626318 | 41 5e                              | pop r14
    0x562631a | 5f                                 | pop rdi
    0x562631b | 5d                                 | pop rbp
    0x562631c | c3                                 | ret
    L_0x562631d:
    0x562631d | 48 8d 0d fc 5a 8c 09               | lea rcx, [rip + 0x98c5afc] ; [0xeeebe20]
    0x5626324 | e8 b7 af 9d fa                     | call 0x12e0
    0x5626329 | 83 3d f0 5a 8c 09 ff               | cmp dword ptr [rip + 0x98c5af0], -0x1 ; [0xeeebe20]
    0x5626330 | 0f 85 62 fa ff ff                  | jne 0x5625d98
    0x5626336 | 48 8d 05 cc 9b 02 05               | lea rax, [rip + 0x5029bcc] ; "readChunk"
    0x562633d | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5626342 | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x5626347 | 48 81 ea f9 4a 01 00               | sub rdx, 0x14af9
    0x562634e | 48 8d 05 ee 2c 90 04               | lea rax, [rip + 0x4902cee] ; "Render"
    0x5626355 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x562635a | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x562635f | 48 81 e9 0b 63 0d 00               | sub rcx, 0xd630b
    0x5626366 | 41 b1 ff                           | mov r9b, 0xff
    0x5626369 | 41 b8 ff ff ff ff                  | mov r8d, 0xffffffff
    0x562636f | e8 fc 12 f1 fd                     | call 0x3537670
    0x5626374 | 48 89 05 9d 5a 8c 09               | mov qword ptr [rip + 0x98c5a9d], rax ; [0xeeebe18]
    0x562637b | 48 8d 0d 9e 5a 8c 09               | lea rcx, [rip + 0x98c5a9e] ; [0xeeebe20]
    0x5626382 | e8 29 b0 9d fa                     | call 0x13b0
    0x5626387 | e9 0c fa ff ff                     | jmp 0x5625d98
  
  === [Sub-Rotina Chamada: 0x54f0180..0x54f03eb via call @0x561f117 (Direct Engine Sub-Call)] ===
    struct SubObj_0x54f0180 {
      /* +0x0 */ double  f64_0;
      /* +0x8 */ int32_t s32_8;
      /* +0xc */ uint8_t u8_c;
      /* +0xd */ uint8_t u8_d;
      /* +0x10 */ float   f32_10;
      /* +0x14 */ float   f32_14;
      /* +0x18 */ float   f32_18;
      /* +0x1c */ float   f32_1c;
      /* +0x20 */ double  f64_20;
      /* +0x28 */ uint16_t u16_28;
      /* +0x2a */ uint8_t u8_2a;
      /* +0x2b */ uint8_t u8_2b;
      /* +0x2c */ uint8_t u8_2c;
      /* +0x30 */ int32_t s32_30;
      /* +0x38 */ uint64_t u64_38;
      /* +0x40 */ uint64_t u64_40;
      /* +0x48 */ uint64_t u64_48;
      /* +0x50 */ uint64_t u64_50;
      /* +0x58 */ uint64_t u64_58;
      /* +0x60 */ uint64_t u64_60;
      /* +0x68 */ uint64_t u64_68;
      /* +0x70 */ uint64_t u64_70;
      /* +0x78 */ uint64_t u64_78;
      /* +0x80 */ uint64_t u64_80;
      /* +0x88 */ uint64_t u64_88;
      /* +0x90 */ uint64_t u64_90;
      /* +0x98 */ uint64_t u64_98;
      /* +0xa0 */ uint64_t u64_a0;
      /* +0xa8 */ uint64_t u64_a8;
      /* +0xb0 */ uint64_t u64_b0;
      /* +0xb8 */ uint64_t u64_b8;
      /* +0xc0 */ uint64_t u64_c0;
      /* +0xc8 */ uint64_t u64_c8;
      /* +0xd0 */ uint64_t u64_d0;
      /* +0xd8 */ uint64_t u64_d8;
      /* +0xe0 */ int32_t s32_e0;
      /* +0xe4 */ int32_t s32_e4;
      /* +0xe8 */ uint8_t u8_e8;
      /* +0xf0 */ uint64_t u64_f0;
      /* +0xf8 */ uint64_t u64_f8;
    };
    
    auto SubObj_0x54f0180::func_0x54f0180(SubObj_0x54f0180* this, void* param_2) {
      this->f64_0 = param_2->f64_0;
      this->s32_8 = param_2->s32_8;
      this->u8_c = param_2->u8_c;
      this->u8_d = param_2->u8_d;
      this->f32_10 = param_2->u64_10;
      this->f32_14 = param_2->s32_14;
      this->f32_18 = param_2->u64_18;
      this->f32_1c = param_2->s32_1c;
      this->f64_20 = param_2->f64_20;
      this->u16_28 = param_2->u16_28;
      this->u8_2a = param_2->u8_2a;
      this->u8_2b = param_2->u8_2b;
      this->u8_2c = param_2->u8_2c;
      this->s32_30 = param_2->s32_30;
      this->u64_38 = param_2->u64_38;
      this->u64_40 = param_2->u64_40;
      param_2->u64_38 = 0;
      param_2->u64_40 = 0;
      this->u64_48 = param_2->u64_48;
      this->u64_50 = param_2->u64_50;
      param_2->u64_48 = 0;
      param_2->u64_50 = 0;
      this->u64_58 = param_2->u64_58;
      this->u64_60 = param_2->u64_60;
      param_2->u64_58 = 0;
      param_2->u64_60 = 0;
      this->u64_68 = param_2->u64_68;
      this->u64_70 = param_2->u64_70;
      param_2->u64_68 = 0;
      param_2->u64_70 = 0;
      this->u64_78 = param_2->u64_78;
      this->u64_80 = param_2->u64_80;
      param_2->u64_78 = 0;
      param_2->u64_80 = 0;
      this->u64_88 = param_2->u64_88;
      this->u64_90 = param_2->u64_90;
      this->u64_98 = param_2->u64_98;
      param_2->u64_90 = 0;
      param_2->u64_98 = 0;
      this->u64_a0 = param_2->u64_a0;
      this->u64_a8 = param_2->u64_a8;
      param_2->u64_a0 = 0;
      param_2->u64_a8 = 0;
      this->u64_b0 = param_2->u64_b0;
      this->u64_b8 = param_2->u64_b8;
      param_2->u64_b0 = 0;
      param_2->u64_b8 = 0;
      this->u64_c0 = param_2->u64_c0;
      this->u64_c8 = param_2->u64_c8;
      this->u64_d0 = param_2->u64_d0;
      this->u64_d8 = param_2->u64_d8;
      param_2->u64_d0 = 0;
      param_2->u64_d8 = 0;
      this->s32_e0 = param_2->s32_e0;
      this->s32_e4 = param_2->s32_e4;
      this->u8_e8 = param_2->u8_e8;
      this->u64_f0 = param_2->u64_f0;
      this->u64_f8 = param_2->u64_f8;
      param_2->u64_f0 = 0;
      param_2->u64_f8 = 0;
      return this;
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x54f0180..0x54f03eb)] ===
    0x54f0180 | f2 0f 10 02                        | movsd xmm0, qword ptr [rdx]
    0x54f0184 | 45 33 c0                           | xor r8d, r8d
    0x54f0187 | f2 0f 11 01                        | movsd qword ptr [rcx], xmm0
    0x54f018b | 8b 42 08                           | mov eax, dword ptr [rdx + 0x8]
    0x54f018e | 89 41 08                           | mov dword ptr [rcx + 0x8], eax
    0x54f0191 | 0f b6 42 0c                        | movzx eax, byte ptr [rdx + 0xc]
    0x54f0195 | 88 41 0c                           | mov byte ptr [rcx + 0xc], al
    0x54f0198 | 0f b6 42 0d                        | movzx eax, byte ptr [rdx + 0xd]
    0x54f019c | 88 41 0d                           | mov byte ptr [rcx + 0xd], al
    0x54f019f | 0f 10 42 10                        | movups xmm0, xmmword ptr [rdx + 0x10]
    0x54f01a3 | 0f 11 41 10                        | movups xmmword ptr [rcx + 0x10], xmm0
    0x54f01a7 | f2 0f 10 4a 20                     | movsd xmm1, qword ptr [rdx + 0x20]
    0x54f01ac | f2 0f 11 49 20                     | movsd qword ptr [rcx + 0x20], xmm1
    0x54f01b1 | 0f b7 42 28                        | movzx eax, word ptr [rdx + 0x28]
    0x54f01b5 | 66 89 41 28                        | mov word ptr [rcx + 0x28], ax
    0x54f01b9 | 0f b6 42 2a                        | movzx eax, byte ptr [rdx + 0x2a]
    0x54f01bd | 88 41 2a                           | mov byte ptr [rcx + 0x2a], al
    0x54f01c0 | 0f b6 42 2b                        | movzx eax, byte ptr [rdx + 0x2b]
    0x54f01c4 | 88 41 2b                           | mov byte ptr [rcx + 0x2b], al
    0x54f01c7 | 0f b6 42 2c                        | movzx eax, byte ptr [rdx + 0x2c]
    0x54f01cb | 88 41 2c                           | mov byte ptr [rcx + 0x2c], al
    0x54f01ce | 8b 42 30                           | mov eax, dword ptr [rdx + 0x30]
    0x54f01d1 | 4c 89 41 38                        | mov qword ptr [rcx + 0x38], r8
    0x54f01d5 | 4c 89 41 40                        | mov qword ptr [rcx + 0x40], r8
    0x54f01d9 | 89 41 30                           | mov dword ptr [rcx + 0x30], eax
    0x54f01dc | 48 8b 42 38                        | mov rax, qword ptr [rdx + 0x38]
    0x54f01e0 | 48 89 41 38                        | mov qword ptr [rcx + 0x38], rax
    0x54f01e4 | 48 8b 42 40                        | mov rax, qword ptr [rdx + 0x40]
    0x54f01e8 | 48 89 41 40                        | mov qword ptr [rcx + 0x40], rax
    0x54f01ec | 4c 89 42 38                        | mov qword ptr [rdx + 0x38], r8
    0x54f01f0 | 4c 89 42 40                        | mov qword ptr [rdx + 0x40], r8
    0x54f01f4 | 4c 89 41 48                        | mov qword ptr [rcx + 0x48], r8
    0x54f01f8 | 4c 89 41 50                        | mov qword ptr [rcx + 0x50], r8
    0x54f01fc | 48 8b 42 48                        | mov rax, qword ptr [rdx + 0x48]
    0x54f0200 | 48 89 41 48                        | mov qword ptr [rcx + 0x48], rax
    0x54f0204 | 48 8b 42 50                        | mov rax, qword ptr [rdx + 0x50]
    0x54f0208 | 48 89 41 50                        | mov qword ptr [rcx + 0x50], rax
    0x54f020c | 4c 89 42 48                        | mov qword ptr [rdx + 0x48], r8
    0x54f0210 | 4c 89 42 50                        | mov qword ptr [rdx + 0x50], r8
    0x54f0214 | 4c 89 41 58                        | mov qword ptr [rcx + 0x58], r8
    0x54f0218 | 4c 89 41 60                        | mov qword ptr [rcx + 0x60], r8
    0x54f021c | 48 8b 42 58                        | mov rax, qword ptr [rdx + 0x58]
    0x54f0220 | 48 89 41 58                        | mov qword ptr [rcx + 0x58], rax
    0x54f0224 | 48 8b 42 60                        | mov rax, qword ptr [rdx + 0x60]
    0x54f0228 | 48 89 41 60                        | mov qword ptr [rcx + 0x60], rax
    0x54f022c | 4c 89 42 58                        | mov qword ptr [rdx + 0x58], r8
    0x54f0230 | 4c 89 42 60                        | mov qword ptr [rdx + 0x60], r8
    0x54f0234 | 4c 89 41 68                        | mov qword ptr [rcx + 0x68], r8
    0x54f0238 | 4c 89 41 70                        | mov qword ptr [rcx + 0x70], r8
    0x54f023c | 48 8b 42 68                        | mov rax, qword ptr [rdx + 0x68]
    0x54f0240 | 48 89 41 68                        | mov qword ptr [rcx + 0x68], rax
    0x54f0244 | 48 8b 42 70                        | mov rax, qword ptr [rdx + 0x70]
    0x54f0248 | 48 89 41 70                        | mov qword ptr [rcx + 0x70], rax
    0x54f024c | 4c 89 42 68                        | mov qword ptr [rdx + 0x68], r8
    0x54f0250 | 4c 89 42 70                        | mov qword ptr [rdx + 0x70], r8
    0x54f0254 | 4c 89 41 78                        | mov qword ptr [rcx + 0x78], r8
    0x54f0258 | 4c 89 81 80 00 00 00               | mov qword ptr [rcx + 0x80], r8
    0x54f025f | 48 8b 42 78                        | mov rax, qword ptr [rdx + 0x78]
    0x54f0263 | 48 89 41 78                        | mov qword ptr [rcx + 0x78], rax
    0x54f0267 | 48 8b 82 80 00 00 00               | mov rax, qword ptr [rdx + 0x80]
    0x54f026e | 48 89 81 80 00 00 00               | mov qword ptr [rcx + 0x80], rax
    0x54f0275 | 4c 89 42 78                        | mov qword ptr [rdx + 0x78], r8
    0x54f0279 | 4c 89 82 80 00 00 00               | mov qword ptr [rdx + 0x80], r8
    0x54f0280 | 48 8b 82 88 00 00 00               | mov rax, qword ptr [rdx + 0x88]
    0x54f0287 | 4c 89 81 90 00 00 00               | mov qword ptr [rcx + 0x90], r8
    0x54f028e | 4c 89 81 98 00 00 00               | mov qword ptr [rcx + 0x98], r8
    0x54f0295 | 48 89 81 88 00 00 00               | mov qword ptr [rcx + 0x88], rax
    0x54f029c | 48 8b 82 90 00 00 00               | mov rax, qword ptr [rdx + 0x90]
    0x54f02a3 | 48 89 81 90 00 00 00               | mov qword ptr [rcx + 0x90], rax
    0x54f02aa | 48 8b 82 98 00 00 00               | mov rax, qword ptr [rdx + 0x98]
    0x54f02b1 | 48 89 81 98 00 00 00               | mov qword ptr [rcx + 0x98], rax
    0x54f02b8 | 4c 89 82 90 00 00 00               | mov qword ptr [rdx + 0x90], r8
    0x54f02bf | 4c 89 82 98 00 00 00               | mov qword ptr [rdx + 0x98], r8
    0x54f02c6 | 4c 89 81 a0 00 00 00               | mov qword ptr [rcx + 0xa0], r8
    0x54f02cd | 4c 89 81 a8 00 00 00               | mov qword ptr [rcx + 0xa8], r8
    0x54f02d4 | 48 8b 82 a0 00 00 00               | mov rax, qword ptr [rdx + 0xa0]
    0x54f02db | 48 89 81 a0 00 00 00               | mov qword ptr [rcx + 0xa0], rax
    0x54f02e2 | 48 8b 82 a8 00 00 00               | mov rax, qword ptr [rdx + 0xa8]
    0x54f02e9 | 48 89 81 a8 00 00 00               | mov qword ptr [rcx + 0xa8], rax
    0x54f02f0 | 4c 89 82 a0 00 00 00               | mov qword ptr [rdx + 0xa0], r8
    0x54f02f7 | 4c 89 82 a8 00 00 00               | mov qword ptr [rdx + 0xa8], r8
    0x54f02fe | 4c 89 81 b0 00 00 00               | mov qword ptr [rcx + 0xb0], r8
    0x54f0305 | 4c 89 81 b8 00 00 00               | mov qword ptr [rcx + 0xb8], r8
    0x54f030c | 48 8b 82 b0 00 00 00               | mov rax, qword ptr [rdx + 0xb0]
    0x54f0313 | 48 89 81 b0 00 00 00               | mov qword ptr [rcx + 0xb0], rax
    0x54f031a | 48 8b 82 b8 00 00 00               | mov rax, qword ptr [rdx + 0xb8]
    0x54f0321 | 48 89 81 b8 00 00 00               | mov qword ptr [rcx + 0xb8], rax
    0x54f0328 | 4c 89 82 b0 00 00 00               | mov qword ptr [rdx + 0xb0], r8
    0x54f032f | 4c 89 82 b8 00 00 00               | mov qword ptr [rdx + 0xb8], r8
    0x54f0336 | 48 8b 82 c0 00 00 00               | mov rax, qword ptr [rdx + 0xc0]
    0x54f033d | 48 89 81 c0 00 00 00               | mov qword ptr [rcx + 0xc0], rax
    0x54f0344 | 48 8b 82 c8 00 00 00               | mov rax, qword ptr [rdx + 0xc8]
    0x54f034b | 48 89 81 c8 00 00 00               | mov qword ptr [rcx + 0xc8], rax
    0x54f0352 | 4c 89 81 d0 00 00 00               | mov qword ptr [rcx + 0xd0], r8
    0x54f0359 | 4c 89 81 d8 00 00 00               | mov qword ptr [rcx + 0xd8], r8
    0x54f0360 | 48 8b 82 d0 00 00 00               | mov rax, qword ptr [rdx + 0xd0]
    0x54f0367 | 48 89 81 d0 00 00 00               | mov qword ptr [rcx + 0xd0], rax
    0x54f036e | 48 8b 82 d8 00 00 00               | mov rax, qword ptr [rdx + 0xd8]
    0x54f0375 | 48 89 81 d8 00 00 00               | mov qword ptr [rcx + 0xd8], rax
    0x54f037c | 4c 89 82 d0 00 00 00               | mov qword ptr [rdx + 0xd0], r8
    0x54f0383 | 4c 89 82 d8 00 00 00               | mov qword ptr [rdx + 0xd8], r8
    0x54f038a | 8b 82 e0 00 00 00                  | mov eax, dword ptr [rdx + 0xe0]
    0x54f0390 | 89 81 e0 00 00 00                  | mov dword ptr [rcx + 0xe0], eax
    0x54f0396 | 8b 82 e4 00 00 00                  | mov eax, dword ptr [rdx + 0xe4]
    0x54f039c | 89 81 e4 00 00 00                  | mov dword ptr [rcx + 0xe4], eax
    0x54f03a2 | 0f b6 82 e8 00 00 00               | movzx eax, byte ptr [rdx + 0xe8]
    0x54f03a9 | 88 81 e8 00 00 00                  | mov byte ptr [rcx + 0xe8], al
    0x54f03af | 4c 89 81 f0 00 00 00               | mov qword ptr [rcx + 0xf0], r8
    0x54f03b6 | 4c 89 81 f8 00 00 00               | mov qword ptr [rcx + 0xf8], r8
    0x54f03bd | 48 8b 82 f0 00 00 00               | mov rax, qword ptr [rdx + 0xf0]
    0x54f03c4 | 48 89 81 f0 00 00 00               | mov qword ptr [rcx + 0xf0], rax
    0x54f03cb | 48 8b 82 f8 00 00 00               | mov rax, qword ptr [rdx + 0xf8]
    0x54f03d2 | 48 89 81 f8 00 00 00               | mov qword ptr [rcx + 0xf8], rax
    0x54f03d9 | 48 8b c1                           | mov rax, rcx
    0x54f03dc | 4c 89 82 f0 00 00 00               | mov qword ptr [rdx + 0xf0], r8
    0x54f03e3 | 4c 89 82 f8 00 00 00               | mov qword ptr [rdx + 0xf8], r8
    0x54f03ea | c3                                 | ret
  
  === [Sub-Rotina Chamada: 0x54f0680..0x54f0773 via call @0x561f128 (Direct Engine Sub-Call)] ===
    struct SubObj_0x54f0680 {
      /* +0x0 */ uint8_t u8_0;
      /* +0x4 */ float   f32_4;
      /* +0x8 */ float   f32_8;
      /* +0xc */ float   f32_c;
      /* +0x10 */ float   f32_10;
      /* +0x14 */ double  f64_14;
      /* +0x78 */ uint64_t u64_78;
      /* +0x80 */ uint64_t u64_80;
      /* +0x88 */ float   f32_88;
      /* +0x8c */ float   f32_8c;
      /* +0x90 */ float   f32_90;
      /* +0x94 */ float   f32_94;
      /* +0x98 */ double  f64_98;
      /* +0xa0 */ float   f32_a0;
      /* +0xa4 */ float   f32_a4;
      /* +0xa8 */ float   f32_a8;
      /* +0xac */ float   f32_ac;
      /* +0xb0 */ float   f32_b0;
      /* +0xb4 */ float   f32_b4;
      /* +0xb8 */ float   f32_b8;
      /* +0xbc */ float   f32_bc;
      /* +0x240 */ uint64_t u64_240;
    };
    
    auto SubObj_0x54f0680::func_0x54f0680(SubObj_0x54f0680* this, void* param_2) {
      this->u8_0 = param_2->u8_0;
      this->f32_4 = param_2->s32_4;
      this->f32_8 = param_2->u64_8;
      this->f32_c = param_2->s32_c;
      this->f32_10 = param_2->u64_10;
      this->f64_14 = param_2->f64_14;
      call_0x1747830(&this->u64_20, param_2 + 0x20);
      this->u64_78 = param_2->u64_78;
      this->u64_80 = param_2->u64_80;
      param_2->u64_78 = 0;
      param_2->u64_80 = 0;
      this->f32_88 = param_2->u64_88;
      this->f32_8c = param_2->s32_8c;
      this->f32_90 = param_2->u64_90;
      this->f32_94 = param_2->s32_94;
      this->f64_98 = param_2->f64_98;
      this->f32_a0 = param_2->u64_a0;
      this->f32_a4 = param_2->s32_a4;
      this->f32_a8 = param_2->u64_a8;
      this->f32_ac = param_2->s32_ac;
      this->f32_b0 = param_2->u64_b0;
      this->f32_b4 = param_2->s32_b4;
      this->f32_b8 = param_2->u64_b8;
      this->f32_bc = param_2->s32_bc;
      call_0x8b24d5c(&this->u64_c0, param_2 + 0xc0, 128, 3, &sym_0x54efa30, &sym_0x4e465b0);
      this->u64_240 = param_2->u64_240;
      return this;
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x54f0680..0x54f0773)] ===
    0x54f0680 | 48 89 5c 24 10                     | mov qword ptr [rsp + 0x10], rbx
    0x54f0685 | 48 89 4c 24 08                     | mov qword ptr [rsp + 0x8], rcx
    0x54f068a | 57                                 | push rdi
    0x54f068b | 48 83 ec 30                        | sub rsp, 0x30
    0x54f068f | 48 8b da                           | mov rbx, rdx
    0x54f0692 | 48 8b f9                           | mov rdi, rcx
    0x54f0695 | 0f b6 02                           | movzx eax, byte ptr [rdx]
    0x54f0698 | 88 01                              | mov byte ptr [rcx], al
    0x54f069a | 0f 10 42 04                        | movups xmm0, xmmword ptr [rdx + 0x4]
    0x54f069e | 0f 11 41 04                        | movups xmmword ptr [rcx + 0x4], xmm0
    0x54f06a2 | f2 0f 10 4a 14                     | movsd xmm1, qword ptr [rdx + 0x14]
    0x54f06a7 | f2 0f 11 49 14                     | movsd qword ptr [rcx + 0x14], xmm1
    0x54f06ac | 48 83 c1 20                        | add rcx, 0x20
    0x54f06b0 | 48 83 c2 20                        | add rdx, 0x20
    0x54f06b4 | e8 77 71 25 fc                     | call 0x1747830
    0x54f06b9 | 90                                 | nop
    0x54f06ba | 33 c9                              | xor ecx, ecx
    0x54f06bc | 48 89 4f 78                        | mov qword ptr [rdi + 0x78], rcx
    0x54f06c0 | 48 89 8f 80 00 00 00               | mov qword ptr [rdi + 0x80], rcx
    0x54f06c7 | 48 8b 43 78                        | mov rax, qword ptr [rbx + 0x78]
    0x54f06cb | 48 89 47 78                        | mov qword ptr [rdi + 0x78], rax
    0x54f06cf | 48 8b 83 80 00 00 00               | mov rax, qword ptr [rbx + 0x80]
    0x54f06d6 | 48 89 87 80 00 00 00               | mov qword ptr [rdi + 0x80], rax
    0x54f06dd | 48 89 4b 78                        | mov qword ptr [rbx + 0x78], rcx
    0x54f06e1 | 48 89 8b 80 00 00 00               | mov qword ptr [rbx + 0x80], rcx
    0x54f06e8 | 0f 10 83 88 00 00 00               | movups xmm0, xmmword ptr [rbx + 0x88]
    0x54f06ef | 0f 11 87 88 00 00 00               | movups xmmword ptr [rdi + 0x88], xmm0
    0x54f06f6 | f2 0f 10 8b 98 00 00 00            | movsd xmm1, qword ptr [rbx + 0x98]
    0x54f06fe | f2 0f 11 8f 98 00 00 00            | movsd qword ptr [rdi + 0x98], xmm1
    0x54f0706 | 0f 10 83 a0 00 00 00               | movups xmm0, xmmword ptr [rbx + 0xa0]
    0x54f070d | 0f 11 87 a0 00 00 00               | movups xmmword ptr [rdi + 0xa0], xmm0
    0x54f0714 | 0f 10 8b b0 00 00 00               | movups xmm1, xmmword ptr [rbx + 0xb0]
    0x54f071b | 0f 11 8f b0 00 00 00               | movups xmmword ptr [rdi + 0xb0], xmm1
    0x54f0722 | 48 8d 93 c0 00 00 00               | lea rdx, [rbx + 0xc0]
    0x54f0729 | 48 8d 8f c0 00 00 00               | lea rcx, [rdi + 0xc0]
    0x54f0730 | 48 8d 05 79 5e 95 ff               | lea rax, [rip - 0x6aa187] ; [0x4e465b0]
    0x54f0737 | 48 89 44 24 28                     | mov qword ptr [rsp + 0x28], rax
    0x54f073c | 48 8d 05 ed f2 ff ff               | lea rax, [rip - 0xd13] ; [0x54efa30]
    0x54f0743 | 48 89 44 24 20                     | mov qword ptr [rsp + 0x20], rax
    0x54f0748 | 41 b9 03 00 00 00                  | mov r9d, 0x3
    0x54f074e | 45 8d 41 7d                        | lea r8d, [r9 + 0x7d]
    0x54f0752 | e8 05 46 63 03                     | call 0x8b24d5c
    0x54f0757 | 48 8b 83 40 02 00 00               | mov rax, qword ptr [rbx + 0x240]
    0x54f075e | 48 89 87 40 02 00 00               | mov qword ptr [rdi + 0x240], rax
    0x54f0765 | 48 8b c7                           | mov rax, rdi
    0x54f0768 | 48 8b 5c 24 48                     | mov rbx, qword ptr [rsp + 0x48]
    0x54f076d | 48 83 c4 30                        | add rsp, 0x30
    0x54f0771 | 5f                                 | pop rdi
    0x54f0772 | c3                                 | ret

[Strings .rdata na função]
  * "readTask"  [@rdata 0xa63b660, ref @0x561f3f0, literal, 8B]
  * "Render"  [@rdata 0x9e52d38, ref @0x561f408, key/identifier]
  * "readChunk_async"  [@rdata 0xa63b420, ref @0x5627175, literal, 15B]
  * "readChunk"  [@rdata 0xa63b410, ref @0x5626347, literal, 9B]

[Co-Flags na mesma função]
  * FFlagSmoothClusterChunkGenMoveVoxelBoxes = true (default)  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagSmoothClusterChunkGenMoveVoxelBoxes.txt
  * DFIntSpinMutexAttemptsBeforeYield = 8 (default, atual = 64)  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/DFIntSpinMutexAttemptsBeforeYield.txt
  * FFlagDebugGridNoiseChannel = false (default)  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagDebugGridNoiseChannel.txt
  * FStringTextureFormatFilterString = "" (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FStringTextureFormatFilterString.txt
  * FFlagSmoothClusterMeshTaskHeuristic = false (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagSmoothClusterMeshTaskHeuristic.txt
  * FFlagSmoothClusterDisableAsyncUpload = false (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagSmoothClusterDisableAsyncUpload.txt
  * DFFlagDebugDisableSmoothClusterCullStaleUpdates = false (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/DFFlagDebugDisableSmoothClusterCullStaleUpdates.txt
  * FFlagTerrainRemoveOrphanedVertices = true (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagTerrainRemoveOrphanedVertices.txt
  * FFlagTerrainMeshChunkReadBoxesInPlace = true (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagTerrainMeshChunkReadBoxesInPlace.txt
  * FFlagTerrainSolidCellFaceOwnership = true (default) [vizinha em .data]  // https://github.com/Soupplex/AllFlagsFunctions-Bytecode/blob/main/flagsbytecode/FFlagTerrainSolidCellFaceOwnership.txt
