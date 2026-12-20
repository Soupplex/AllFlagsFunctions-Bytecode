FFlag     : DFFlagDebugDisableVoxelAsyncReadMeshing
RVA .data : 0xe092bb0
XREFs     : 1 total (1 em runtime)
Insn RVA  : 0x561f53f
Operação  : 0x561f53f: cmp byte [flag], imm8 ; fn=0x561f410..0x561f8b2

[Disassembly .text]
  === [Resumo do Efeito da FFlag no Engine (RBX::EngineSubsystem)] ===
    Classe  : RBX::EngineSubsystem (Inferido)
    Padrão  : DFFlagDebugDisableVoxelAsyncReadMeshing = false (default) [bool, mode=2]
    Papel   : Chave condicional (if/else gate) que ativa ou desativa este bloco de execução
    Fórmula : DebugDisableVoxelAsyncReadMeshing
  
  === [Contexto do Chamador (Parent Caller Stack Trace & RCX/RDX)] ===
    Caller @0x561d8c0 (in fn_0x561d750): call 0x561f410  [rcx = rcx (this), arg2 = rdx/xmm1 (param_2)]
  
  === [Decompilacao C++ da Funcao 0x561f410..0x561f8b2] ===
    // FFlag: DFFlagDebugDisableVoxelAsyncReadMeshing(false)
    // Co-flags: FFlagSmoothClusterChunkGenMoveVoxelBoxes(true), DFIntSpinMutexAttemptsBeforeYield(8)
    struct RBX::EngineSubsystem {
      /* +0x0 */ uint64_t u64_0;
      /* +0x8 */ int32_t s32_8;
      /* +0xc */ uint8_t u8_c;
      /* +0xc0 */ void*   ptr_c0;
    };
    
    void RBX::EngineSubsystem::func_0x561f410(RBX::EngineSubsystem* this, void* param_2, void* param_3, int64_t param_4, int64_t param_5, int64_t param_6, int64_t param_7, int64_t param_8) {
      void* local_0x40 = param_4;
      uint64_t local_0x6b8 = this;
      void* local_0x48 = param_6;
      uint64_t local_0x30;
    
      if (global_0xeeebf10 > (__readgsqword(0x58)[global_0xefa29f8 * 8])[40]) {
        call_0x12e0(&sym_0xeeebf10);
    
        if (global_0xeeebf10 == -1) {
          local_0x30 = "Render";
          global_0xeeebf08 = call_0x35376d0("Render", "readTask", -1, 255);
          call_0x13b0(&sym_0xeeebf10);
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
      call_0x3536940(&local_0x70, global_0xeeebf08, -1, 0, 0);
      void* prev_s32_8;
      int32_t atomic_43;
      int32_t atomic_41;
      int32_t atomic_39;
      int32_t atomic_37;
      int32_t atomic_35;
      void* prev_0x8_3;
      int32_t atomic_31;
      void* prev_0x8_2;
      int32_t atomic_29;
      void* prev_0x8_4;
      int32_t atomic_45;
      int32_t atomic_33;
    
      if (param_8->u8_0 == 0) {
        if (this->ptr_c0->u8_15 != 0 && !DFFlagDebugDisableVoxelAsyncReadMeshing) { // current: false
          call_0x5627270(this, param_3, param_5, param_7);
        } else {
          uint64_t local_0x120;
          call_0x56261b0(&local_0x120, this);
          uint64_t local_0x368;
    
          if (local_0x368 != 0) {
            if (FFlagSmoothClusterChunkGenMoveVoxelBoxes) { // current: true
              local_0x30 = param_5->u64_0;
              void* prev_u64_0 = param_5->u64_0;
              uint64_t local_0x6c0;
              call_0x54f0600(&local_0x6c0, this);
              uint64_t local_0x7c0;
              call_0x54f0b00(&local_0x7c0, &local_0x120);
              void* local_0x38 = &prev_u64_0->u64_20;
              uint64_t i_ecx = 0;
              do {
                int64_t v1 = i_ecx;
                int32_t v2 = 0;
                int64_t ret_0x33e5cc0_23;
    
                if ((DFIntSpinMutexAttemptsBeforeYield > 0 ? DFIntSpinMutexAttemptsBeforeYield : 1) <= 0) {
                  ret_0x33e5cc0_23 = call_0x33e5cc0(v1, v2);
    
                  if ((uint8_t)ret_0x33e5cc0_23 == 0) continue;
                  call_0x33e5d90(1);
                }
    
                int32_t i_edx = 0;
                int32_t atomic_14;
                do {
                  atomic_14 = atomic_exchange(&local_0x38->s32_0, 1);
    
                  if (atomic_14 == 0) {
                    L_0x561f5fd:
                    uint64_t local_0x370;
                    call_0x54f0600(&local_0x370, &local_0x6c0);
                    uint64_t local_0x470;
                    call_0x54f0b00(&local_0x470, &local_0x7c0);
                    call_0x561c520(local_0x30, &local_0x370, &local_0x6b8);
                    call_0x54f4d40(&local_0x470);
                    call_0x54f4b20(&local_0x370);
                    local_0x38->s32_0 = 0;
                    call_0x54f4d40(&local_0x7c0);
                    call_0x54f4b20(&local_0x6c0);
                    uint64_t local_0x50 = &local_0x370;
    
                    if (local_0x368 != 0) {
                    call_0x54f4d40(&local_0x120);
                    }
    
                    atomic_fetch_sub(&param_7->s32_0, 1);
                    call_0x3537eb0(&local_0x70, -1, 0);
                    call_0x54f4b20(this);
    
                    if (param_2->ptr_8) {
                    atomic_29 = atomic_fetch_sub(&param_2->ptr_8->s32_8, 1);
    
                    if (atomic_29 == 1) {
                    prev_0x8_2 = param_2->ptr_8;
                    prev_0x8_2->vfunc_0x0(prev_0x8_2);
                    atomic_31 = atomic_fetch_sub(&prev_0x8_2->s32_c, 1);
    
                    if (atomic_31 == 1) {
                    prev_0x8_2->vfunc_0x8(prev_0x8_2);
                    }
                    }
                    }
    
                    if (param_3->ptr_8) {
                    atomic_33 = atomic_fetch_sub(&param_3->ptr_8->s32_8, 1);
    
                    if (atomic_33 == 1) {
                    prev_0x8_3 = param_3->ptr_8;
                    prev_0x8_3->vfunc_0x0(prev_0x8_3);
                    atomic_35 = atomic_fetch_sub(&prev_0x8_3->s32_c, 1);
    
                    if (atomic_35 == 1) {
                    prev_0x8_3->vfunc_0x8(prev_0x8_3);
                    }
                    }
                    }
    
                    if (local_0x40->ptr_8) {
                    atomic_37 = atomic_fetch_sub(&local_0x40->ptr_8->s32_c, 1);
    
                    if (atomic_37 == 1) {
                    local_0x40->ptr_8->vfunc_0x8();
                    }
                    }
    
                    if (param_5->ptr_8) {
                    atomic_39 = atomic_fetch_sub(&param_5->ptr_8->s32_8, 1);
    
                    if (atomic_39 == 1) {
                    prev_0x8_4 = param_5->ptr_8;
                    prev_0x8_4->vfunc_0x0(prev_0x8_4);
                    atomic_41 = atomic_fetch_sub(&prev_0x8_4->s32_c, 1);
    
                    if (atomic_41 == 1) {
                    prev_0x8_4->vfunc_0x8(prev_0x8_4);
                    }
                    }
                    }
    
                    if (local_0x48->ptr_8) {
                    atomic_43 = atomic_fetch_sub(&local_0x48->ptr_8->s32_8, 1);
    
                    if (atomic_43 == 1) {
                    prev_s32_8 = local_0x48->ptr_8;
                    prev_s32_8->vfunc_0x0(prev_s32_8);
                    atomic_45 = atomic_fetch_sub(&prev_s32_8->s32_c, 1);
    
                    if (atomic_45 == 1) {
                    prev_s32_8->vfunc_0x8(prev_s32_8);
                    }
    
                    return;
                    }
                    }
    
                    return;
                  }
    
                  i_edx++;
                } while (i_edx < (DFIntSpinMutexAttemptsBeforeYield > 0 ? DFIntSpinMutexAttemptsBeforeYield : 1));
    
                v1 = atomic_14;
                v2 = i_edx;
                ret_0x33e5cc0_23 = call_0x33e5cc0(v1, v2);
    
                if ((uint8_t)ret_0x33e5cc0_23 == 0) continue;
                call_0x33e5d90(1);
              } while (true);
    
              goto L_0x561f5fd;
            }
    
            uint64_t local_0xa10;
            call_0x54f0870(&local_0xa10, this);
            uint64_t local_0xb10;
            call_0x54f0c00(&local_0xb10, &local_0x120);
            call_0x5625fb0(param_5->u64_0, &local_0xa10);
            call_0x54f4d40(&local_0xb10);
            call_0x54f4b20(&local_0xa10);
          } else {
            auto local_0x58 = std::bit_cast<double>(this->u64_0);
            auto local_0x60 = this->s32_8;
            auto local_0x64 = this->u8_c;
            call_0x5625e50(param_3->u64_0, &local_0x58);
          }
    
          if (local_0x368 != 0) {
            call_0x54f4d40(&local_0x120);
          }
    
          atomic_fetch_sub(&param_7->s32_0, 1);
        }
      }
    
      call_0x3537eb0(&local_0x70, -1, 0);
      call_0x54f4b20(this);
    
      if (param_2->ptr_8) {
        atomic_29 = atomic_fetch_sub(&param_2->ptr_8->s32_8, 1);
    
        if (atomic_29 == 1) {
          prev_0x8_2 = param_2->ptr_8;
          prev_0x8_2->vfunc_0x0(prev_0x8_2);
          atomic_31 = atomic_fetch_sub(&prev_0x8_2->s32_c, 1);
    
          if (atomic_31 == 1) {
            prev_0x8_2->vfunc_0x8(prev_0x8_2);
          }
        }
      }
    
      if (param_3->ptr_8) {
        atomic_33 = atomic_fetch_sub(&param_3->ptr_8->s32_8, 1);
    
        if (atomic_33 == 1) {
          prev_0x8_3 = param_3->ptr_8;
          prev_0x8_3->vfunc_0x0(prev_0x8_3);
          atomic_35 = atomic_fetch_sub(&prev_0x8_3->s32_c, 1);
    
          if (atomic_35 == 1) {
            prev_0x8_3->vfunc_0x8(prev_0x8_3);
          }
        }
      }
    
      if (local_0x40->ptr_8) {
        atomic_37 = atomic_fetch_sub(&local_0x40->ptr_8->s32_c, 1);
    
        if (atomic_37 == 1) {
          local_0x40->ptr_8->vfunc_0x8();
        }
      }
    
      if (param_5->ptr_8) {
        atomic_39 = atomic_fetch_sub(&param_5->ptr_8->s32_8, 1);
    
        if (atomic_39 == 1) {
          prev_0x8_4 = param_5->ptr_8;
          prev_0x8_4->vfunc_0x0(prev_0x8_4);
          atomic_41 = atomic_fetch_sub(&prev_0x8_4->s32_c, 1);
    
          if (atomic_41 == 1) {
            prev_0x8_4->vfunc_0x8(prev_0x8_4);
          }
        }
      }
    
      if (!local_0x48->ptr_8) return;
      atomic_43 = atomic_fetch_sub(&local_0x48->ptr_8->s32_8, 1);
    
      if (atomic_43 != 1) return;
      prev_s32_8 = local_0x48->ptr_8;
      prev_s32_8->vfunc_0x0(prev_s32_8);
      atomic_45 = atomic_fetch_sub(&prev_s32_8->s32_c, 1);
    
      if (atomic_45 == 1) {
        prev_s32_8->vfunc_0x8(prev_s32_8);
      }
    
      return;
    }
  
  === [Instrucoes x86-64 Decodificadas (Alinhadas por RVA & Bytes)] ===
    0x561f410 | 40 55                              | push rbp
    0x561f412 | 53                                 | push rbx
    0x561f413 | 56                                 | push rsi
    0x561f414 | 57                                 | push rdi
    0x561f415 | 41 54                              | push r12
    0x561f417 | 41 55                              | push r13
    0x561f419 | 41 56                              | push r14
    0x561f41b | 41 57                              | push r15
    0x561f41d | 48 8d ac 24 88 f3 ff ff            | lea rbp, [rsp - 0xc78]
    0x561f425 | 48 81 ec 78 0d 00 00               | sub rsp, 0xd78
    0x561f42c | 48 8b 05 c5 0e ae 08               | mov rax, qword ptr [rip + 0x8ae0ec5] ; __security_cookie (0xe1002f8)
    0x561f433 | 48 33 c4                           | xor rax, rsp
    0x561f436 | 48 89 85 60 0c 00 00               | mov qword ptr [rbp + 0xc60], rax
    0x561f43d | 49 8b c1                           | mov rax, r9
    0x561f440 | 48 89 44 24 40                     | mov qword ptr [rsp + 0x40], rax
    0x561f445 | 4d 8b f0                           | mov r14, r8
    0x561f448 | 4c 8b ea                           | mov r13, rdx
    0x561f44b | 48 8b f1                           | mov rsi, rcx
    0x561f44e | 48 89 8d b8 05 00 00               | mov qword ptr [rbp + 0x5b8], rcx
    0x561f455 | 48 89 55 f0                        | mov qword ptr [rbp - 0x10], rdx
    0x561f459 | 4c 89 45 f8                        | mov qword ptr [rbp - 0x8], r8
    0x561f45d | 48 89 45 00                        | mov qword ptr [rbp], rax
    0x561f461 | 4c 8b bd e0 0c 00 00               | mov r15, qword ptr [rbp + 0xce0]
    0x561f468 | 4c 89 7d 08                        | mov qword ptr [rbp + 0x8], r15
    0x561f46c | 48 8b 85 e8 0c 00 00               | mov rax, qword ptr [rbp + 0xce8]
    0x561f473 | 48 89 44 24 48                     | mov qword ptr [rsp + 0x48], rax
    0x561f478 | 48 89 45 10                        | mov qword ptr [rbp + 0x10], rax
    0x561f47c | 4c 8b a5 f0 0c 00 00               | mov r12, qword ptr [rbp + 0xcf0]
    0x561f483 | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x561f48c | 8b 05 66 35 98 09                  | mov eax, dword ptr [rip + 0x9983566] ; [0xefa29f8]
    0x561f492 | ba 28 00 00 00                     | mov edx, 0x28
    0x561f497 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x561f49b | 48 c7 c3 ff ff ff ff               | mov rbx, -0x1
    0x561f4a2 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x561f4a5 | 39 05 65 ca 8c 09                  | cmp dword ptr [rip + 0x98cca65], eax ; [0xeeebf10]
    0x561f4ab | 0f 8f 96 03 00 00                  | jg 0x561f847
    L_0x561f4b1:
    0x561f4b1 | 0f 57 c0                           | xorps xmm0, xmm0
    0x561f4b4 | 66 0f 7f 44 24 70                  | movdqa xmmword ptr [rsp + 0x70], xmm0
    0x561f4ba | 0f 57 c9                           | xorps xmm1, xmm1
    0x561f4bd | 66 0f 7f 4d 80                     | movdqa xmmword ptr [rbp - 0x80], xmm1
    0x561f4c2 | 66 0f 6f 05 86 8f 80 04            | movdqa xmm0, xmmword ptr [rip + 0x4808f86] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x561f4ca | 66 0f 7f 45 90                     | movdqa xmmword ptr [rbp - 0x70], xmm0
    0x561f4cf | 66 0f 7f 4d a0                     | movdqa xmmword ptr [rbp - 0x60], xmm1
    0x561f4d4 | 33 c0                              | xor eax, eax
    0x561f4d6 | 48 89 45 b0                        | mov qword ptr [rbp - 0x50], rax
    0x561f4da | 48 89 45 b8                        | mov qword ptr [rbp - 0x48], rax
    0x561f4de | 48 89 45 c0                        | mov qword ptr [rbp - 0x40], rax
    0x561f4e2 | 48 89 45 c8                        | mov qword ptr [rbp - 0x38], rax
    0x561f4e6 | 89 45 d0                           | mov dword ptr [rbp - 0x30], eax
    0x561f4e9 | 48 89 45 d8                        | mov qword ptr [rbp - 0x28], rax
    0x561f4ed | 48 89 45 e0                        | mov qword ptr [rbp - 0x20], rax
    0x561f4f1 | 88 44 24 20                        | mov byte ptr [rsp + 0x20], al
    0x561f4f5 | 45 33 c9                           | xor r9d, r9d
    0x561f4f8 | 4c 8b c3                           | mov r8, rbx
    0x561f4fb | 48 8b 15 06 ca 8c 09               | mov rdx, qword ptr [rip + 0x98cca06] ; [0xeeebf08]
    0x561f502 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f507 | e8 34 74 f1 fd                     | call 0x3536940
    0x561f50c | 90                                 | nop
    0x561f50d | 48 8b 85 f8 0c 00 00               | mov rax, qword ptr [rbp + 0xcf8]
    0x561f514 | 0f b6 10                           | movzx edx, byte ptr [rax]
    0x561f517 | 90                                 | nop
    0x561f518 | 84 d2                              | test dl, dl
    0x561f51a | 74 16                              | je 0x561f532
    0x561f51c | 45 33 c0                           | xor r8d, r8d
    0x561f51f | 48 8b d3                           | mov rdx, rbx
    0x561f522 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f527 | e8 84 89 f1 fd                     | call 0x3537eb0
    0x561f52c | 90                                 | nop
    0x561f52d | e9 fa 01 00 00                     | jmp 0x561f72c
    L_0x561f532:
    0x561f532 | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x561f539 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x561f53d | 74 1f                              | je 0x561f55e
    0x561f53f | 80 3d 6a 36 a7 08 00               | cmp byte ptr [rip + 0x8a7366a], 0x0 ; DFFlagDebugDisableVoxelAsyncReadMeshing
    0x561f546 | 75 16                              | jne 0x561f55e
    0x561f548 | 4d 8b cc                           | mov r9, r12
    0x561f54b | 4d 8b c7                           | mov r8, r15
    0x561f54e | 49 8b d6                           | mov rdx, r14
    0x561f551 | 48 8b ce                           | mov rcx, rsi
    0x561f554 | e8 17 7d 00 00                     | call 0x5627270
    0x561f559 | e9 bd 01 00 00                     | jmp 0x561f71b
    L_0x561f55e:
    0x561f55e | 48 8b d6                           | mov rdx, rsi
    0x561f561 | 48 8d 4d 20                        | lea rcx, [rbp + 0x20]
    0x561f565 | e8 46 6c 00 00                     | call 0x56261b0
    0x561f56a | 90                                 | nop
    0x561f56b | 80 bd 68 02 00 00 00               | cmp byte ptr [rbp + 0x268], 0x0
    0x561f572 | 0f 84 65 01 00 00                  | je 0x561f6dd
    0x561f578 | 48 8b d6                           | mov rdx, rsi
    0x561f57b | 80 3d 76 36 a7 08 00               | cmp byte ptr [rip + 0x8a73676], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x561f582 | 0f 84 0d 01 00 00                  | je 0x561f695
    0x561f588 | 49 8b 3f                           | mov rdi, qword ptr [r15]
    0x561f58b | 48 89 7c 24 30                     | mov qword ptr [rsp + 0x30], rdi
    0x561f590 | 48 8d 8d c0 05 00 00               | lea rcx, [rbp + 0x5c0]
    0x561f597 | e8 64 10 ed ff                     | call 0x54f0600
    0x561f59c | 90                                 | nop
    0x561f59d | 48 8d 55 20                        | lea rdx, [rbp + 0x20]
    0x561f5a1 | 48 8d 8d c0 06 00 00               | lea rcx, [rbp + 0x6c0]
    0x561f5a8 | e8 53 15 ed ff                     | call 0x54f0b00
    0x561f5ad | 90                                 | nop
    0x561f5ae | 48 8d 47 20                        | lea rax, [rdi + 0x20]
    0x561f5b2 | 48 89 44 24 38                     | mov qword ptr [rsp + 0x38], rax
    0x561f5b7 | 8b 05 23 ab a4 08                  | mov eax, dword ptr [rip + 0x8a4ab23] ; DFIntSpinMutexAttemptsBeforeYield
    0x561f5bd | bf 01 00 00 00                     | mov edi, 0x1
    0x561f5c2 | 85 c0                              | test eax, eax
    0x561f5c4 | 0f 4f f8                           | cmovg edi, eax
    L_0x561f5c7:
    0x561f5c7 | 33 d2                              | xor edx, edx
    0x561f5c9 | 85 ff                              | test edi, edi
    0x561f5cb | 7e 1e                              | jle 0x561f5eb
    0x561f5cd | 0f 1f 00                           | nop
    L_0x561f5d0:
    0x561f5d0 | b9 01 00 00 00                     | mov ecx, 0x1
    0x561f5d5 | 48 8b 44 24 38                     | mov rax, qword ptr [rsp + 0x38]
    0x561f5da | 87 08                              | xchg dword ptr [rax], ecx
    0x561f5dc | 85 c9                              | test ecx, ecx
    0x561f5de | 0f 95 c0                           | setne al
    0x561f5e1 | 84 c0                              | test al, al
    0x561f5e3 | 74 18                              | je 0x561f5fd
    0x561f5e5 | ff c2                              | inc edx
    0x561f5e7 | 3b d7                              | cmp edx, edi
    0x561f5e9 | 7c e5                              | jl 0x561f5d0
    L_0x561f5eb:
    0x561f5eb | e8 d0 66 dc fd                     | call 0x33e5cc0
    0x561f5f0 | 84 c0                              | test al, al
    0x561f5f2 | 74 d3                              | je 0x561f5c7
    0x561f5f4 | b1 01                              | mov cl, 0x1
    0x561f5f6 | e8 95 67 dc fd                     | call 0x33e5d90
    0x561f5fb | eb ca                              | jmp 0x561f5c7
    L_0x561f5fd:
    0x561f5fd | 48 8d 85 70 02 00 00               | lea rax, [rbp + 0x270]
    0x561f604 | 48 89 44 24 50                     | mov qword ptr [rsp + 0x50], rax
    0x561f609 | 48 8d 95 c0 05 00 00               | lea rdx, [rbp + 0x5c0]
    0x561f610 | 48 8d 8d 70 02 00 00               | lea rcx, [rbp + 0x270]
    0x561f617 | e8 e4 0f ed ff                     | call 0x54f0600
    0x561f61c | 90                                 | nop
    0x561f61d | 48 8d 95 c0 06 00 00               | lea rdx, [rbp + 0x6c0]
    0x561f624 | 48 8d 8d 70 03 00 00               | lea rcx, [rbp + 0x370]
    0x561f62b | e8 d0 14 ed ff                     | call 0x54f0b00
    0x561f630 | 90                                 | nop
    0x561f631 | 48 8d 85 70 02 00 00               | lea rax, [rbp + 0x270]
    0x561f638 | 48 89 44 24 50                     | mov qword ptr [rsp + 0x50], rax
    0x561f63d | 4c 8d 85 b8 05 00 00               | lea r8, [rbp + 0x5b8]
    0x561f644 | 48 8d 95 70 02 00 00               | lea rdx, [rbp + 0x270]
    0x561f64b | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x561f650 | e8 cb ce ff ff                     | call 0x561c520
    0x561f655 | 90                                 | nop
    0x561f656 | 48 8d 8d 70 03 00 00               | lea rcx, [rbp + 0x370]
    0x561f65d | e8 de 56 ed ff                     | call 0x54f4d40
    0x561f662 | 48 8d 8d 70 02 00 00               | lea rcx, [rbp + 0x270]
    0x561f669 | e8 b2 54 ed ff                     | call 0x54f4b20
    0x561f66e | 90                                 | nop
    0x561f66f | 90                                 | nop
    0x561f670 | 48 8b 44 24 38                     | mov rax, qword ptr [rsp + 0x38]
    0x561f675 | c7 00 00 00 00 00                  | mov dword ptr [rax], 0x0
    0x561f67b | 48 8d 8d c0 06 00 00               | lea rcx, [rbp + 0x6c0]
    0x561f682 | e8 b9 56 ed ff                     | call 0x54f4d40
    0x561f687 | 48 8d 8d c0 05 00 00               | lea rcx, [rbp + 0x5c0]
    0x561f68e | e8 8d 54 ed ff                     | call 0x54f4b20
    0x561f693 | eb 6f                              | jmp 0x561f704
    L_0x561f695:
    0x561f695 | 48 8d 8d 10 09 00 00               | lea rcx, [rbp + 0x910]
    0x561f69c | e8 cf 11 ed ff                     | call 0x54f0870
    0x561f6a1 | 90                                 | nop
    0x561f6a2 | 48 8d 55 20                        | lea rdx, [rbp + 0x20]
    0x561f6a6 | 48 8d 8d 10 0a 00 00               | lea rcx, [rbp + 0xa10]
    0x561f6ad | e8 4e 15 ed ff                     | call 0x54f0c00
    0x561f6b2 | 90                                 | nop
    0x561f6b3 | 48 8d 95 10 09 00 00               | lea rdx, [rbp + 0x910]
    0x561f6ba | 49 8b 0f                           | mov rcx, qword ptr [r15]
    0x561f6bd | e8 ee 68 00 00                     | call 0x5625fb0
    0x561f6c2 | 90                                 | nop
    0x561f6c3 | 48 8d 8d 10 0a 00 00               | lea rcx, [rbp + 0xa10]
    0x561f6ca | e8 71 56 ed ff                     | call 0x54f4d40
    0x561f6cf | 48 8d 8d 10 09 00 00               | lea rcx, [rbp + 0x910]
    0x561f6d6 | e8 45 54 ed ff                     | call 0x54f4b20
    0x561f6db | eb 27                              | jmp 0x561f704
    L_0x561f6dd:
    0x561f6dd | f2 0f 10 06                        | movsd xmm0, qword ptr [rsi]
    0x561f6e1 | f2 0f 11 44 24 58                  | movsd qword ptr [rsp + 0x58], xmm0
    0x561f6e7 | 8b 46 08                           | mov eax, dword ptr [rsi + 0x8]
    0x561f6ea | 89 44 24 60                        | mov dword ptr [rsp + 0x60], eax
    0x561f6ee | 0f b6 46 0c                        | movzx eax, byte ptr [rsi + 0xc]
    0x561f6f2 | 89 44 24 64                        | mov dword ptr [rsp + 0x64], eax
    0x561f6f6 | 48 8d 54 24 58                     | lea rdx, [rsp + 0x58]
    0x561f6fb | 49 8b 0e                           | mov rcx, qword ptr [r14]
    0x561f6fe | e8 4d 67 00 00                     | call 0x5625e50
    0x561f703 | 90                                 | nop
    L_0x561f704:
    0x561f704 | 80 bd 68 02 00 00 00               | cmp byte ptr [rbp + 0x268], 0x0
    0x561f70b | 74 09                              | je 0x561f716
    0x561f70d | 48 8d 4d 20                        | lea rcx, [rbp + 0x20]
    0x561f711 | e8 2a 56 ed ff                     | call 0x54f4d40
    L_0x561f716:
    0x561f716 | f0 41 ff 0c 24                     | lock dec dword ptr [r12]
    L_0x561f71b:
    0x561f71b | 45 33 c0                           | xor r8d, r8d
    0x561f71e | 48 8b d3                           | mov rdx, rbx
    0x561f721 | 48 8d 4c 24 70                     | lea rcx, [rsp + 0x70]
    0x561f726 | e8 85 87 f1 fd                     | call 0x3537eb0
    0x561f72b | 90                                 | nop
    L_0x561f72c:
    0x561f72c | 48 8b ce                           | mov rcx, rsi
    0x561f72f | e8 ec 53 ed ff                     | call 0x54f4b20
    0x561f734 | 90                                 | nop
    0x561f735 | 49 8b 7d 08                        | mov rdi, qword ptr [r13 + 0x8]
    0x561f739 | 48 85 ff                           | test rdi, rdi
    0x561f73c | 74 2a                              | je 0x561f768
    0x561f73e | 8b c3                              | mov eax, ebx
    0x561f740 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f745 | 83 f8 01                           | cmp eax, 0x1
    0x561f748 | 75 1e                              | jne 0x561f768
    0x561f74a | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f74d | 48 8b cf                           | mov rcx, rdi
    0x561f750 | ff 10                              | call qword ptr [rax]
    0x561f752 | 8b c3                              | mov eax, ebx
    0x561f754 | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f759 | 83 f8 01                           | cmp eax, 0x1
    0x561f75c | 75 0a                              | jne 0x561f768
    0x561f75e | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f761 | 48 8b cf                           | mov rcx, rdi
    0x561f764 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f767 | 90                                 | nop
    L_0x561f768:
    0x561f768 | 49 8b 7e 08                        | mov rdi, qword ptr [r14 + 0x8]
    0x561f76c | 48 85 ff                           | test rdi, rdi
    0x561f76f | 74 2a                              | je 0x561f79b
    0x561f771 | 8b c3                              | mov eax, ebx
    0x561f773 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f778 | 83 f8 01                           | cmp eax, 0x1
    0x561f77b | 75 1e                              | jne 0x561f79b
    0x561f77d | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f780 | 48 8b cf                           | mov rcx, rdi
    0x561f783 | ff 10                              | call qword ptr [rax]
    0x561f785 | 8b c3                              | mov eax, ebx
    0x561f787 | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f78c | 83 f8 01                           | cmp eax, 0x1
    0x561f78f | 75 0a                              | jne 0x561f79b
    0x561f791 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f794 | 48 8b cf                           | mov rcx, rdi
    0x561f797 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f79a | 90                                 | nop
    L_0x561f79b:
    0x561f79b | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x561f7a0 | 48 8b 49 08                        | mov rcx, qword ptr [rcx + 0x8]
    0x561f7a4 | 48 85 c9                           | test rcx, rcx
    0x561f7a7 | 74 13                              | je 0x561f7bc
    0x561f7a9 | 8b c3                              | mov eax, ebx
    0x561f7ab | f0 0f c1 41 0c                     | lock xadd dword ptr [rcx + 0xc], eax
    0x561f7b0 | 83 f8 01                           | cmp eax, 0x1
    0x561f7b3 | 75 07                              | jne 0x561f7bc
    0x561f7b5 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x561f7b8 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f7bb | 90                                 | nop
    L_0x561f7bc:
    0x561f7bc | 49 8b 7f 08                        | mov rdi, qword ptr [r15 + 0x8]
    0x561f7c0 | 48 85 ff                           | test rdi, rdi
    0x561f7c3 | 74 2a                              | je 0x561f7ef
    0x561f7c5 | 8b c3                              | mov eax, ebx
    0x561f7c7 | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f7cc | 83 f8 01                           | cmp eax, 0x1
    0x561f7cf | 75 1e                              | jne 0x561f7ef
    0x561f7d1 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f7d4 | 48 8b cf                           | mov rcx, rdi
    0x561f7d7 | ff 10                              | call qword ptr [rax]
    0x561f7d9 | 8b c3                              | mov eax, ebx
    0x561f7db | f0 0f c1 47 0c                     | lock xadd dword ptr [rdi + 0xc], eax
    0x561f7e0 | 83 f8 01                           | cmp eax, 0x1
    0x561f7e3 | 75 0a                              | jne 0x561f7ef
    0x561f7e5 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f7e8 | 48 8b cf                           | mov rcx, rdi
    0x561f7eb | ff 50 08                           | call qword ptr [rax + 0x8]
    0x561f7ee | 90                                 | nop
    L_0x561f7ef:
    0x561f7ef | 48 8b 7c 24 48                     | mov rdi, qword ptr [rsp + 0x48]
    0x561f7f4 | 48 8b 7f 08                        | mov rdi, qword ptr [rdi + 0x8]
    0x561f7f8 | 48 85 ff                           | test rdi, rdi
    0x561f7fb | 74 27                              | je 0x561f824
    0x561f7fd | 8b c3                              | mov eax, ebx
    0x561f7ff | f0 0f c1 47 08                     | lock xadd dword ptr [rdi + 0x8], eax
    0x561f804 | 83 f8 01                           | cmp eax, 0x1
    0x561f807 | 75 1b                              | jne 0x561f824
    0x561f809 | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f80c | 48 8b cf                           | mov rcx, rdi
    0x561f80f | ff 10                              | call qword ptr [rax]
    0x561f811 | f0 0f c1 5f 0c                     | lock xadd dword ptr [rdi + 0xc], ebx
    0x561f816 | 83 fb 01                           | cmp ebx, 0x1
    0x561f819 | 75 09                              | jne 0x561f824
    0x561f81b | 48 8b 07                           | mov rax, qword ptr [rdi]
    0x561f81e | 48 8b cf                           | mov rcx, rdi
    0x561f821 | ff 50 08                           | call qword ptr [rax + 0x8]
    L_0x561f824:
    0x561f824 | 48 8b 8d 60 0c 00 00               | mov rcx, qword ptr [rbp + 0xc60]
    0x561f82b | 48 33 cc                           | xor rcx, rsp
    0x561f82e | e8 6d 59 50 03                     | call 0x8b251a0 ; __security_check_cookie
    0x561f833 | 48 81 c4 78 0d 00 00               | add rsp, 0xd78
    0x561f83a | 41 5f                              | pop r15
    0x561f83c | 41 5e                              | pop r14
    0x561f83e | 41 5d                              | pop r13
    0x561f840 | 41 5c                              | pop r12
    0x561f842 | 5f                                 | pop rdi
    0x561f843 | 5e                                 | pop rsi
    0x561f844 | 5b                                 | pop rbx
    0x561f845 | 5d                                 | pop rbp
    0x561f846 | c3                                 | ret
    L_0x561f847:
    0x561f847 | 48 8d 0d c2 c6 8c 09               | lea rcx, [rip + 0x98cc6c2] ; [0xeeebf10]
    0x561f84e | e8 8d 1a 9e fa                     | call 0x12e0
    0x561f853 | 39 1d b7 c6 8c 09                  | cmp dword ptr [rip + 0x98cc6b7], ebx ; [0xeeebf10]
    0x561f859 | 0f 85 52 fc ff ff                  | jne 0x561f4b1
    0x561f85f | 48 8d 05 f7 3e 02 05               | lea rax, [rip + 0x5023ef7] ; "readTask"
    0x561f866 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x561f86b | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x561f870 | 48 81 ea fd 80 00 00               | sub rdx, 0x80fd
    0x561f877 | 48 8d 05 f3 cc 83 04               | lea rax, [rip + 0x483ccf3] ; "Render"
    0x561f87e | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x561f883 | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x561f888 | 48 81 e9 39 98 00 00               | sub rcx, 0x9839
    0x561f88f | 41 b1 ff                           | mov r9b, 0xff
    0x561f892 | 44 8b c3                           | mov r8d, ebx
    0x561f895 | e8 36 7e f1 fd                     | call 0x35376d0
    0x561f89a | 48 89 05 67 c6 8c 09               | mov qword ptr [rip + 0x98cc667], rax ; [0xeeebf08]
    0x561f8a1 | 48 8d 0d 68 c6 8c 09               | lea rcx, [rip + 0x98cc668] ; [0xeeebf10]
    0x561f8a8 | e8 03 1b 9e fa                     | call 0x13b0
    0x561f8ad | e9 ff fb ff ff                     | jmp 0x561f4b1
  
  === [Sub-Rotina Chamada: 0x5627270..0x562763a via call @0x561f554 (Direct Engine Sub-Call)] ===
    // Flags: FFlagDebugGridNoiseChannel(false)
    struct SubObj_0x5627270 {
      /* +0xd */ uint8_t u8_d;
      /* +0xc0 */ void*   ptr_c0;
      /* +0xf0 */ uint64_t u64_f0;
    };
    
    void SubObj_0x5627270::func_0x5627270(SubObj_0x5627270* this, void* param_2, void* param_3, int64_t param_4) {
      if (global_0xeeebeb0 > (__readgsqword(0x58)[global_0xefa29f8 * 8])[40]) {
        call_0x12e0(&sym_0xeeebeb0);
    
        if (global_0xeeebeb0 == -1) {
          global_0xeeebea8 = call_0x35376d0("Render", "readChunk_async", -1, 255);
          call_0x13b0(&sym_0xeeebeb0);
        }
      }
    
      uint64_t local_0xb0 = 0;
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
      call_0x3536940(&local_0xb0, global_0xeeebea8, -1, 0, 0);
      uint64_t local_0x80;
      auto* f_c0 = this->ptr_c0;
      call_0x4a14100(&this->u64_10, &local_0x80, ((f_c0->u8_15 != 0 ? 3 : (f_c0->s32_14 != 0) + 1) + 2) << this->u8_d);
      uint64_t local_0x298 = global_0xa0351c0;
      int32_t v1 = 3;
      float fstk_2;
    
      if (FFlagDebugGridNoiseChannel) { // current: false
        v1 = 4;
        fstk_2 = 3;
      } else {
        fstk_2 = 0.0;
      }
    
      auto local_0xa0 = &local_0x298;
      auto local_0xa8 = v1;
      auto local_0x29c = *(uint32_t*)((uint8_t*)&global_0xa0351c0 + 0x4);
      auto local_0x2a0 = *(uint32_t*)((uint8_t*)&global_0xa0351c0 + 0x8);
      auto local_0x2a4 = *(uint32_t*)((uint8_t*)&global_0xa0351c0 + 0xc);
      auto local_0x2a8 = 2;
      auto local_0x2ac = 0.0;
      auto local_0x2b0 = fstk_2;
      auto local_0x2b4 = 0.0;
      auto local_0x2b8 = 0.0;
      auto local_0x2bc = 0.0;
      auto local_0x2c0 = 0.0;
      auto local_0x2c4 = 0.0;
      auto local_0x2c8 = 0.0;
      auto local_0x2cc = 0;
      uint64_t local_0x130;
      auto* f_c0_2 = this->ptr_c0;
      auto v2 = f_c0_2->vfunc_0x28(f_c0_2, &local_0x130, &local_0x80, &local_0xa0, this->u8_d);
      auto ret_0x42b4530_7 = call_0x42b4530(56);
      int64_t v3 = ret_0x42b4530_7;
    
      if (ret_0x42b4530_7 != 0) {
        memset(&ret_0x42b4530_7->u64_0, 0, 16);
        ret_0x42b4530_7->s32_8 = 1;
        ret_0x42b4530_7->s32_c = 1;
        ret_0x42b4530_7->u64_0 = &sym_0xa63b6d8;
        call_0x4a9bbf0(ret_0x42b4530_7 + 0x10, v2);
      } else {
        v3 = 0;
      }
    
      void* local_0x40 = v3;
      auto local_0x38 = v3 + 0x10;
      auto local_0x70 = &local_0x298;
      auto local_0x78 = v1;
      call_0x856390(&this->u64_f0, &local_0x38);
    
      if (local_0x40) {
        int32_t atomic_10 = atomic_fetch_sub(&local_0x40->s32_8, 1);
    
        if (atomic_10 == 1) {
          local_0x40->vfunc_0x0(local_0x40);
          int32_t atomic_12 = atomic_fetch_sub(&local_0x40->s32_c, 1);
    
          if (atomic_12 == 1) {
            local_0x40->vfunc_0x8();
          }
        }
      }
    
      call_0x4a9be80(&local_0x130);
      uint64_t local_0x158 = 0;
    
      if (param_2->ptr_8) {
        atomic_fetch_add(&param_2->ptr_8->s32_8, 1);
      }
    
      local_0x158 = param_2->u64_0;
      uint64_t local_0x168 = 0;
    
      if (param_3->ptr_8) {
        atomic_fetch_add(&param_3->ptr_8->s32_8, 1);
      }
    
      local_0x168 = param_3->u64_0;
      void* prev_u64_f0 = this->u64_f0;
      uint64_t local_0x178;
      call_0x54f0870(&local_0x178, this);
      auto ret_0x42b4b40_16 = call_0x42b4b40(320, 8);
      auto local_0x160 = param_2->ptr_8;
      auto local_0x170 = param_3->ptr_8;
      call_0x561cda0(ret_0x42b4b40_16, &local_0x158);
      call_0x561d040(&local_0x158);
      auto local_0x48 = ret_0x42b4b40_16;
      auto local_0x50 = 320;
      auto local_0x58 = 8;
      auto local_0x60 = (&sym_0xa63b720 | 0x4ULL) & 0xfffffffffffffffdULL;
      call_0x4a9d7a0(prev_u64_f0, &local_0x48);
      call_0x3537eb0(&local_0xb0, -1, 0);
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x5627270..0x562763a)] ===
    0x5627270 | 48 89 5c 24 20                     | mov qword ptr [rsp + 0x20], rbx
    0x5627275 | 55                                 | push rbp
    0x5627276 | 56                                 | push rsi
    0x5627277 | 57                                 | push rdi
    0x5627278 | 41 54                              | push r12
    0x562727a | 41 55                              | push r13
    0x562727c | 41 56                              | push r14
    0x562727e | 41 57                              | push r15
    0x5627280 | 48 8d ac 24 20 fe ff ff            | lea rbp, [rsp - 0x1e0]
    0x5627288 | 48 81 ec e0 02 00 00               | sub rsp, 0x2e0
    0x562728f | 48 8b 05 62 90 ad 08               | mov rax, qword ptr [rip + 0x8ad9062] ; __security_cookie (0xe1002f8)
    0x5627296 | 48 33 c4                           | xor rax, rsp
    0x5627299 | 48 89 85 d0 01 00 00               | mov qword ptr [rbp + 0x1d0], rax
    0x56272a0 | 4d 8b e1                           | mov r12, r9
    0x56272a3 | 4d 8b f8                           | mov r15, r8
    0x56272a6 | 4c 8b f2                           | mov r14, rdx
    0x56272a9 | 48 8b f9                           | mov rdi, rcx
    0x56272ac | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x56272b5 | 8b 05 3d b7 97 09                  | mov eax, dword ptr [rip + 0x997b73d] ; [0xefa29f8]
    0x56272bb | ba 28 00 00 00                     | mov edx, 0x28
    0x56272c0 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x56272c4 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x56272c7 | 39 05 e3 4b 8c 09                  | cmp dword ptr [rip + 0x98c4be3], eax ; [0xeeebeb0]
    0x56272cd | 0f 8f f8 02 00 00                  | jg 0x56275cb
    L_0x56272d3:
    0x56272d3 | 0f 57 c0                           | xorps xmm0, xmm0
    0x56272d6 | 66 0f 7f 45 b0                     | movdqa xmmword ptr [rbp - 0x50], xmm0
    0x56272db | 0f 57 c9                           | xorps xmm1, xmm1
    0x56272de | 66 0f 7f 4d c0                     | movdqa xmmword ptr [rbp - 0x40], xmm1
    0x56272e3 | 66 0f 6f 05 65 11 80 04            | movdqa xmm0, xmmword ptr [rip + 0x4801165] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x56272eb | 66 0f 7f 45 d0                     | movdqa xmmword ptr [rbp - 0x30], xmm0
    0x56272f0 | 66 0f 7f 4d e0                     | movdqa xmmword ptr [rbp - 0x20], xmm1
    0x56272f5 | 45 33 ed                           | xor r13d, r13d
    0x56272f8 | 4c 89 6d f0                        | mov qword ptr [rbp - 0x10], r13
    0x56272fc | 4c 89 6d f8                        | mov qword ptr [rbp - 0x8], r13
    0x5627300 | 4c 89 6d 00                        | mov qword ptr [rbp], r13
    0x5627304 | 4c 89 6d 08                        | mov qword ptr [rbp + 0x8], r13
    0x5627308 | 44 89 6d 10                        | mov dword ptr [rbp + 0x10], r13d
    0x562730c | 4c 89 6d 18                        | mov qword ptr [rbp + 0x18], r13
    0x5627310 | 4c 89 6d 20                        | mov qword ptr [rbp + 0x20], r13
    0x5627314 | 44 88 6c 24 20                     | mov byte ptr [rsp + 0x20], r13b
    0x5627319 | 45 33 c9                           | xor r9d, r9d
    0x562731c | 4d 8d 45 ff                        | lea r8, [r13 - 0x1]
    0x5627320 | 48 8b 15 81 4b 8c 09               | mov rdx, qword ptr [rip + 0x98c4b81] ; [0xeeebea8]
    0x5627327 | 48 8d 4d b0                        | lea rcx, [rbp - 0x50]
    0x562732b | e8 10 f6 f0 fd                     | call 0x3536940
    0x5627330 | 90                                 | nop
    0x5627331 | 48 8b 87 c0 00 00 00               | mov rax, qword ptr [rdi + 0xc0]
    0x5627338 | 41 8d 5d 03                        | lea ebx, [r13 + 0x3]
    0x562733c | 44 38 68 15                        | cmp byte ptr [rax + 0x15], r13b
    0x5627340 | 74 05                              | je 0x5627347
    0x5627342 | 44 8b c3                           | mov r8d, ebx
    0x5627345 | eb 0e                              | jmp 0x5627355
    L_0x5627347:
    0x5627347 | 45 8b c5                           | mov r8d, r13d
    0x562734a | 44 38 68 14                        | cmp byte ptr [rax + 0x14], r13b
    0x562734e | 41 0f 95 c0                        | setne r8b
    0x5627352 | 41 ff c0                           | inc r8d
    L_0x5627355:
    0x5627355 | 41 83 c0 02                        | add r8d, 0x2
    0x5627359 | 0f b6 4f 0d                        | movzx ecx, byte ptr [rdi + 0xd]
    0x562735d | 41 d3 e0                           | shl r8d, cl
    0x5627360 | 48 8d 55 80                        | lea rdx, [rbp - 0x80]
    0x5627364 | 48 8d 4f 10                        | lea rcx, [rdi + 0x10]
    0x5627368 | e8 93 cd 3e ff                     | call 0x4a14100
    0x562736d | 66 0f 6f 05 4b de a0 04            | movdqa xmm0, xmmword ptr [rip + 0x4a0de4b] ; {0x1, 0x0} [0xa0351c0]
    0x5627375 | f3 0f 7f 85 98 01 00 00            | movdqu xmmword ptr [rbp + 0x198], xmm0
    0x562737d | c7 85 a8 01 00 00 02 00 00 00      | mov dword ptr [rbp + 0x1a8], 0x2
    0x5627387 | 0f 57 c9                           | xorps xmm1, xmm1
    0x562738a | 33 c0                              | xor eax, eax
    0x562738c | 0f 11 8d ac 01 00 00               | movups xmmword ptr [rbp + 0x1ac], xmm1
    0x5627393 | 0f 11 8d bc 01 00 00               | movups xmmword ptr [rbp + 0x1bc], xmm1
    0x562739a | 89 85 cc 01 00 00                  | mov dword ptr [rbp + 0x1cc], eax
    0x56273a0 | 38 05 62 94 a5 08                  | cmp byte ptr [rip + 0x8a59462], al ; FFlagDebugGridNoiseChannel
    0x56273a6 | 74 14                              | je 0x56273bc
    0x56273a8 | 48 89 5c 24 30                     | mov qword ptr [rsp + 0x30], rbx
    0x56273ad | 48 8b c3                           | mov rax, rbx
    0x56273b0 | 48 89 9d b0 01 00 00               | mov qword ptr [rbp + 0x1b0], rbx
    0x56273b7 | bb 04 00 00 00                     | mov ebx, 0x4
    L_0x56273bc:
    0x56273bc | 48 8b 8f c0 00 00 00               | mov rcx, qword ptr [rdi + 0xc0]
    0x56273c3 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x56273c6 | 4c 8b 50 28                        | mov r10, qword ptr [rax + 0x28]
    0x56273ca | 0f b6 47 0d                        | movzx eax, byte ptr [rdi + 0xd]
    0x56273ce | 48 8d 95 98 01 00 00               | lea rdx, [rbp + 0x198]
    0x56273d5 | 48 89 54 24 70                     | mov qword ptr [rsp + 0x70], rdx
    0x56273da | 48 89 5c 24 78                     | mov qword ptr [rsp + 0x78], rbx
    0x56273df | 0f 28 44 24 70                     | movaps xmm0, xmmword ptr [rsp + 0x70]
    0x56273e4 | 66 0f 7f 45 a0                     | movdqa xmmword ptr [rbp - 0x60], xmm0
    0x56273e9 | 88 44 24 20                        | mov byte ptr [rsp + 0x20], al
    0x56273ed | 4c 8d 4d a0                        | lea r9, [rbp - 0x60]
    0x56273f1 | 4c 8d 45 80                        | lea r8, [rbp - 0x80]
    0x56273f5 | 48 8d 55 30                        | lea rdx, [rbp + 0x30]
    0x56273f9 | 41 ff d2                           | call r10
    0x56273fc | 48 8b f0                           | mov rsi, rax
    0x56273ff | b9 38 00 00 00                     | mov ecx, 0x38
    0x5627404 | e8 27 d1 c8 fe                     | call 0x42b4530
    0x5627409 | 48 8b d8                           | mov rbx, rax
    0x562740c | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5627411 | 48 85 c0                           | test rax, rax
    0x5627414 | 74 2c                              | je 0x5627442
    0x5627416 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5627419 | 0f 11 00                           | movups xmmword ptr [rax], xmm0
    0x562741c | c7 40 08 01 00 00 00               | mov dword ptr [rax + 0x8], 0x1
    0x5627423 | c7 40 0c 01 00 00 00               | mov dword ptr [rax + 0xc], 0x1
    0x562742a | 48 8d 05 a7 42 01 05               | lea rax, [rip + 0x50142a7] ; [0xa63b6d8]
    0x5627431 | 48 89 03                           | mov qword ptr [rbx], rax
    0x5627434 | 48 8d 4b 10                        | lea rcx, [rbx + 0x10]
    0x5627438 | 48 8b d6                           | mov rdx, rsi
    0x562743b | e8 b0 47 47 ff                     | call 0x4a9bbf0
    0x5627440 | eb 03                              | jmp 0x5627445
    L_0x5627442:
    0x5627442 | 49 8b dd                           | mov rbx, r13
    L_0x5627445:
    0x5627445 | 48 8d 43 10                        | lea rax, [rbx + 0x10]
    0x5627449 | 48 89 44 24 38                     | mov qword ptr [rsp + 0x38], rax
    0x562744e | 48 89 5c 24 40                     | mov qword ptr [rsp + 0x40], rbx
    0x5627453 | 48 8d 54 24 38                     | lea rdx, [rsp + 0x38]
    0x5627458 | 48 8d 8f f0 00 00 00               | lea rcx, [rdi + 0xf0]
    0x562745f | e8 2c ef 22 fb                     | call 0x856390
    0x5627464 | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x5627469 | 48 85 c9                           | test rcx, rcx
    0x562746c | 74 37                              | je 0x56274a5
    0x562746e | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x5627473 | f0 0f c1 41 08                     | lock xadd dword ptr [rcx + 0x8], eax
    0x5627478 | 83 f8 01                           | cmp eax, 0x1
    0x562747b | 75 28                              | jne 0x56274a5
    0x562747d | 48 8b 5c 24 40                     | mov rbx, qword ptr [rsp + 0x40]
    0x5627482 | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x5627485 | 48 8b cb                           | mov rcx, rbx
    0x5627488 | ff 10                              | call qword ptr [rax]
    0x562748a | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x562748f | f0 0f c1 43 0c                     | lock xadd dword ptr [rbx + 0xc], eax
    0x5627494 | 83 f8 01                           | cmp eax, 0x1
    0x5627497 | 75 0c                              | jne 0x56274a5
    0x5627499 | 48 8b 4c 24 40                     | mov rcx, qword ptr [rsp + 0x40]
    0x562749e | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x56274a1 | ff 50 08                           | call qword ptr [rax + 0x8]
    0x56274a4 | 90                                 | nop
    L_0x56274a5:
    0x56274a5 | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x56274a9 | e8 d2 49 47 ff                     | call 0x4a9be80
    0x56274ae | 48 8b 9f f0 00 00 00               | mov rbx, qword ptr [rdi + 0xf0]
    0x56274b5 | 0f 57 c0                           | xorps xmm0, xmm0
    0x56274b8 | f3 0f 7f 45 58                     | movdqu xmmword ptr [rbp + 0x58], xmm0
    0x56274bd | 49 8b 4e 08                        | mov rcx, qword ptr [r14 + 0x8]
    0x56274c1 | 48 85 c9                           | test rcx, rcx
    0x56274c4 | 74 08                              | je 0x56274ce
    0x56274c6 | f0 ff 41 08                        | lock inc dword ptr [rcx + 0x8]
    0x56274ca | 49 8b 4e 08                        | mov rcx, qword ptr [r14 + 0x8]
    L_0x56274ce:
    0x56274ce | 49 8b 06                           | mov rax, qword ptr [r14]
    0x56274d1 | 48 89 45 58                        | mov qword ptr [rbp + 0x58], rax
    0x56274d5 | 48 89 4d 60                        | mov qword ptr [rbp + 0x60], rcx
    0x56274d9 | f3 0f 7f 45 68                     | movdqu xmmword ptr [rbp + 0x68], xmm0
    0x56274de | 49 8b 4f 08                        | mov rcx, qword ptr [r15 + 0x8]
    0x56274e2 | 48 85 c9                           | test rcx, rcx
    0x56274e5 | 74 08                              | je 0x56274ef
    0x56274e7 | f0 ff 41 08                        | lock inc dword ptr [rcx + 0x8]
    0x56274eb | 49 8b 4f 08                        | mov rcx, qword ptr [r15 + 0x8]
    L_0x56274ef:
    0x56274ef | 49 8b 07                           | mov rax, qword ptr [r15]
    0x56274f2 | 48 89 45 68                        | mov qword ptr [rbp + 0x68], rax
    0x56274f6 | 48 89 4d 70                        | mov qword ptr [rbp + 0x70], rcx
    0x56274fa | 48 8b d7                           | mov rdx, rdi
    0x56274fd | 48 8d 4d 78                        | lea rcx, [rbp + 0x78]
    0x5627501 | e8 6a 93 ec ff                     | call 0x54f0870
    0x5627506 | 0f 10 45 80                        | movups xmm0, xmmword ptr [rbp - 0x80]
    0x562750a | 0f 11 85 78 01 00 00               | movups xmmword ptr [rbp + 0x178], xmm0
    0x5627511 | f2 0f 10 4d 90                     | movsd xmm1, qword ptr [rbp - 0x70]
    0x5627516 | f2 0f 11 8d 88 01 00 00            | movsd qword ptr [rbp + 0x188], xmm1
    0x562751e | 4c 89 a5 90 01 00 00               | mov qword ptr [rbp + 0x190], r12
    0x5627525 | 48 8d 45 58                        | lea rax, [rbp + 0x58]
    0x5627529 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x562752e | 4c 89 6c 24 60                     | mov qword ptr [rsp + 0x60], r13
    0x5627533 | ba 08 00 00 00                     | mov edx, 0x8
    0x5627538 | b9 40 01 00 00                     | mov ecx, 0x140
    0x562753d | e8 fe d5 c8 fe                     | call 0x42b4b40
    0x5627542 | 48 89 44 24 48                     | mov qword ptr [rsp + 0x48], rax
    0x5627547 | 48 c7 44 24 50 40 01 00 00         | mov qword ptr [rsp + 0x50], 0x140
    0x5627550 | 48 c7 44 24 58 08 00 00 00         | mov qword ptr [rsp + 0x58], 0x8
    0x5627559 | 48 8d 55 58                        | lea rdx, [rbp + 0x58]
    0x562755d | 48 8b c8                           | mov rcx, rax
    0x5627560 | e8 3b 58 ff ff                     | call 0x561cda0
    0x5627565 | 48 8d 05 b4 41 01 05               | lea rax, [rip + 0x50141b4] ; [0xa63b720]
    0x562756c | 48 83 c8 04                        | or rax, 0x4
    0x5627570 | 48 83 e0 fd                        | and rax, -0x3
    0x5627574 | 48 89 44 24 60                     | mov qword ptr [rsp + 0x60], rax
    0x5627579 | 48 8d 4d 58                        | lea rcx, [rbp + 0x58]
    0x562757d | e8 be 5a ff ff                     | call 0x561d040
    0x5627582 | 48 8d 54 24 48                     | lea rdx, [rsp + 0x48]
    0x5627587 | 48 8b cb                           | mov rcx, rbx
    0x562758a | e8 11 62 47 ff                     | call 0x4a9d7a0
    0x562758f | 90                                 | nop
    0x5627590 | 45 33 c0                           | xor r8d, r8d
    0x5627593 | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x5627597 | 48 8d 4d b0                        | lea rcx, [rbp - 0x50]
    0x562759b | e8 10 09 f1 fd                     | call 0x3537eb0
    0x56275a0 | 90                                 | nop
    0x56275a1 | 48 8b 8d d0 01 00 00               | mov rcx, qword ptr [rbp + 0x1d0]
    0x56275a8 | 48 33 cc                           | xor rcx, rsp
    0x56275ab | e8 f0 db 4f 03                     | call 0x8b251a0 ; __security_check_cookie
    0x56275b0 | 48 8b 9c 24 38 03 00 00            | mov rbx, qword ptr [rsp + 0x338]
    0x56275b8 | 48 81 c4 e0 02 00 00               | add rsp, 0x2e0
    0x56275bf | 41 5f                              | pop r15
    0x56275c1 | 41 5e                              | pop r14
    0x56275c3 | 41 5d                              | pop r13
    0x56275c5 | 41 5c                              | pop r12
    0x56275c7 | 5f                                 | pop rdi
    0x56275c8 | 5e                                 | pop rsi
    0x56275c9 | 5d                                 | pop rbp
    0x56275ca | c3                                 | ret
    L_0x56275cb:
    0x56275cb | 48 8d 0d de 48 8c 09               | lea rcx, [rip + 0x98c48de] ; [0xeeebeb0]
    0x56275d2 | e8 09 9d 9d fa                     | call 0x12e0
    0x56275d7 | 83 3d d2 48 8c 09 ff               | cmp dword ptr [rip + 0x98c48d2], -0x1 ; [0xeeebeb0]
    0x56275de | 0f 85 ef fc ff ff                  | jne 0x56272d3
    0x56275e4 | 48 8d 05 87 bc 01 05               | lea rax, [rip + 0x501bc87] ; "readChunk_async"
    0x56275eb | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x56275f0 | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x56275f5 | 48 81 ea 52 7e 00 00               | sub rdx, 0x7e52
    0x56275fc | 48 8d 05 0f c1 8d 04               | lea rax, [rip + 0x48dc10f] ; "Render"
    0x5627603 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x5627608 | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x562760d | 48 81 e9 da 09 0b 00               | sub rcx, 0xb09da
    0x5627614 | 41 b1 ff                           | mov r9b, 0xff
    0x5627617 | 41 b8 ff ff ff ff                  | mov r8d, 0xffffffff
    0x562761d | e8 ae 00 f1 fd                     | call 0x35376d0
    0x5627622 | 48 89 05 7f 48 8c 09               | mov qword ptr [rip + 0x98c487f], rax ; [0xeeebea8]
    0x5627629 | 48 8d 0d 80 48 8c 09               | lea rcx, [rip + 0x98c4880] ; [0xeeebeb0]
    0x5627630 | e8 7b 9d 9d fa                     | call 0x13b0
    0x5627635 | e9 99 fc ff ff                     | jmp 0x56272d3
  
  === [Sub-Rotina Chamada: 0x56261b0..0x562680c via call @0x561f565 (Direct Engine Sub-Call)] ===
    // Flags: FFlagSmoothClusterChunkGenMoveVoxelBoxes(true)
    struct SubObj_0x56261b0 {
      /* +0x248 */ uint8_t u8_248;
    };
    
    auto SubObj_0x56261b0::func_0x56261b0(SubObj_0x56261b0* this, void* param_2) {
      if (global_0xeeebea0 > (__readgsqword(0x58)[global_0xefa29f8 * 8])[40]) {
        call_0x12e0(&sym_0xeeebea0);
    
        if (global_0xeeebea0 == -1) {
          global_0xeeebe98 = call_0x35376d0("Render", "readChunk", -1, 255);
          call_0x13b0(&sym_0xeeebea0);
        }
      }
    
      uint64_t local_0x130 = 0;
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
      call_0x3536940(&local_0x130, global_0xeeebe98, -1, 0, 0);
      uint64_t local_0x68;
      call_0x4a14100(param_2 + 0x10, &local_0x68, ((param_2->ptr_c0->u8_15 != 0 ? 3 : (param_2->ptr_c0->u8_14 != 0) + 1) + 2) << param_2->u8_d);
      uint64_t local_0x1d0;
      param_2->ptr_c0->vfunc_0x20(param_2->ptr_c0, &local_0x1d0, &local_0x68, param_2->u8_d, 1, 2);
      uint64_t local_0x1e8;
      uint64_t local_0x1e0;
      uint64_t local_0x1f0;
    
      if (local_0x1e8 == 0) {
        this->u8_248 = 0;
    
        if (local_0x1e0 != &local_0x1f0) {
          call_0x42b45a0(local_0x1e0);
        }
      } else {
        uint64_t local_0x230 = 0;
        int32_t local_0x250;
        call_0x4a12600(&local_0x250);
        void* local_0x2b0 = 0;
        uint64_t local_0x2b8 = 2139095039;
        uint64_t local_0x2d0 = 0;
        uint64_t local_0x2e0 = 0;
        uint64_t local_0x2f0;
        VCRUNTIME140!memset(&local_0x2f0, 0, 384);
        call_0x561bd10(&local_0x2f0, 3, &sym_0x4e46a30);
        uint64_t local_0x260;
    
        if (FFlagSmoothClusterChunkGenMoveVoxelBoxes) { // current: true
          call_0xaa4ad0(&local_0x260, &local_0x1e0);
        } else {
          call_0xd7ea80(&local_0x260, &local_0x1e0);
        }
    
        auto ret_0x4a54b40_12 = call_0x4a54b40(param_2->ptr_c0);
        uint64_t local_0x120 = std::bit_cast<double>(param_2->u64_20);
        float local_0x60 = std::bit_cast<double>((float)((int32_t)4 >> (uint8_t)ret_0x4a54b40_12) * (float)local_0x120);
        local_0x2b8 = (float)param_2->u64_10 * (float)((int32_t)4 >> (uint8_t)ret_0x4a54b40_12);
        uint8_t v1 = 4;
    
        if (param_2->ptr_c0->u8_15 != 0) {
          v1 = param_2->u8_c;
        }
    
        uint64_t local_0x1b0;
        auto ret_0x5621540_13 = call_0x5621540(&local_0x1b0, &local_0x68, v1, ret_0x4a54b40_12);
        local_0x2d0 = ret_0x5621540_13->u64_0;
        local_0x2e0 = ret_0x5621540_13->u64_10;
        int64_t local_0x118 = param_2->u64_18;
        int64_t local_0x110 = param_2->u64_10;
        int64_t local_0x2a8 = 0;
        int64_t local_0x238 = 0;
        float local_0x2c0 = (float)((int32_t)4 >> (uint8_t)ret_0x4a54b40_12) * (float)param_2->u64_18;
        int64_t local_0x240 = 0;
        int32_t local_0x248 = 0;
        float local_0x2ac = 0.0;
        int64_t local_0x234 = local_0x68;
        float local_0x2b4 = 0.0;
        uint64_t local_0x70;
        int64_t local_0x23c = local_0x70;
        int32_t local_0x2bc = 2139095039;
        uint64_t local_0x78;
        double local_0x244 = std::bit_cast<double>(local_0x78);
        int64_t local_0x2c4 = *(uint32_t*)((uint8_t*)&global_0xa63b7a0 + 0x4);
        double local_0x2c8 = std::bit_cast<double>(local_0x60);
        int64_t local_0x2cc = *(uint32_t*)((uint8_t*)&global_0xa63b7a0 + 0xc);
        float local_0x2d4 = ret_0x5621540_13->s32_4;
        float local_0x2d8 = ret_0x5621540_13->u64_8;
        float local_0x2dc = ret_0x5621540_13->s32_c;
        float local_0x2e4 = ret_0x5621540_13->s32_14;
        float local_0x2e8 = ret_0x5621540_13->u64_18;
        float local_0x2ec = ret_0x5621540_13->s32_1c;
        local_0x250 = local_0x1d0;
        uint64_t local_0x1d4;
        int32_t local_0x254 = local_0x1d4;
        int32_t local_0x258;
        uint64_t local_0x1d8;
        local_0x258 = local_0x1d8;
        uint64_t local_0x1dc;
        int32_t local_0x25c = local_0x1dc;
        int32_t local_0x2a0;
        uint64_t local_0x220;
        local_0x2a0 = local_0x220;
    
        if (param_2->ptr_c0->u8_15 == 0 && (uint32_t)(param_2->u8_c + 1) < 5) {
          uint64_t local_0x318;
          uint8_t* i_ebx = &local_0x318;
          int32_t i_edi = 0;
          local_0x118 = param_2->u64_18;
          local_0x110 = param_2->u64_10;
          local_0x2a8 = 0;
          local_0x238 = 0;
          local_0x2c0 = (float)((int32_t)4 >> (uint8_t)ret_0x4a54b40_12) * (float)param_2->u64_18;
          local_0x240 = 0;
          local_0x248 = 0;
          local_0x2ac = 0.0;
          local_0x234 = local_0x68;
          local_0x2b4 = 0.0;
          local_0x23c = local_0x70;
          local_0x2bc = 2139095039;
          local_0x244 = std::bit_cast<double>(local_0x78);
          local_0x2c4 = *(uint32_t*)((uint8_t*)&global_0xa63b7a0 + 0x4);
          local_0x2c8 = std::bit_cast<double>(local_0x60);
          local_0x2cc = *(uint32_t*)((uint8_t*)&global_0xa63b7a0 + 0xc);
          local_0x2d4 = ret_0x5621540_13->s32_4;
          local_0x2d8 = ret_0x5621540_13->u64_8;
          local_0x2dc = ret_0x5621540_13->s32_c;
          local_0x2e4 = ret_0x5621540_13->s32_14;
          local_0x2e8 = ret_0x5621540_13->u64_18;
          local_0x2ec = ret_0x5621540_13->s32_1c;
          local_0x250 = local_0x1d0;
          local_0x254 = local_0x1d4;
          local_0x258 = local_0x1d8;
          local_0x25c = local_0x1dc;
          local_0x2a0 = local_0x220;
          do {
            uint64_t local_0x80;
            call_0x5626810(&local_0x80, param_2, (uint8_t)i_edi);
            uint64_t local_0xb0;
            uint64_t local_0x100;
    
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
                call_0xaa4ad0(i_ebx + 8, &local_0xb0);
              } else {
                call_0xd7ea80(i_ebx + 8, &local_0xb0);
              }
    
              uint64_t local_0xf0;
              i_ebx->s32_48 = local_0xf0;
              uint64_t local_0xf8;
              i_ebx->u8_50 = local_0xf8;
            }
    
            uint64_t local_0xc0;
    
            if (local_0x100 != 0 && local_0xb0 != &local_0xc0) {
              call_0x42b45a0(local_0xb0);
            }
    
            i_edi++;
            i_ebx += 0x80;
          } while (i_edi < 3);
        }
    
        call_0x54f0b00(this, &local_0x230);
        this->u8_248 = 1;
        call_0x8b24d0c(&local_0x2f0, 128, 3, &sym_0x4e46a30);
    
        if (local_0x2b0) {
          int32_t atomic_20 = atomic_fetch_sub(&local_0x2b0->s32_8, 1);
    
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
          call_0x42b45a0(local_0x260);
        }
    
        if (local_0x1e0 != &local_0x1f0) {
          call_0x42b45a0(local_0x1e0);
        }
      }
    
      call_0x3537eb0(&local_0x130, -1, 0);
      return this;
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x56261b0..0x562680c)] ===
    0x56261b0 | 48 8b c4                           | mov rax, rsp
    0x56261b3 | 48 89 58 18                        | mov qword ptr [rax + 0x18], rbx
    0x56261b7 | 48 89 70 20                        | mov qword ptr [rax + 0x20], rsi
    0x56261bb | 55                                 | push rbp
    0x56261bc | 57                                 | push rdi
    0x56261bd | 41 56                              | push r14
    0x56261bf | 48 8d a8 38 fc ff ff               | lea rbp, [rax - 0x3c8]
    0x56261c6 | 48 81 ec b0 04 00 00               | sub rsp, 0x4b0
    0x56261cd | 0f 29 70 d8                        | movaps xmmword ptr [rax - 0x28], xmm6
    0x56261d1 | 0f 29 78 c8                        | movaps xmmword ptr [rax - 0x38], xmm7
    0x56261d5 | 48 8b 05 1c a1 ad 08               | mov rax, qword ptr [rip + 0x8ada11c] ; __security_cookie (0xe1002f8)
    0x56261dc | 48 33 c4                           | xor rax, rsp
    0x56261df | 48 89 85 80 03 00 00               | mov qword ptr [rbp + 0x380], rax
    0x56261e6 | 48 8b f2                           | mov rsi, rdx
    0x56261e9 | 4c 8b f1                           | mov r14, rcx
    0x56261ec | 48 89 4c 24 30                     | mov qword ptr [rsp + 0x30], rcx
    0x56261f1 | 65 48 8b 0c 25 58 00 00 00         | mov rcx, qword ptr gs:[0x58]
    0x56261fa | 8b 05 f8 c7 97 09                  | mov eax, dword ptr [rip + 0x997c7f8] ; [0xefa29f8]
    0x5626200 | ba 28 00 00 00                     | mov edx, 0x28
    0x5626205 | 48 8b 0c c1                        | mov rcx, qword ptr [rcx + rax*8]
    0x5626209 | 8b 04 0a                           | mov eax, dword ptr [rdx + rcx]
    0x562620c | 39 05 8e 5c 8c 09                  | cmp dword ptr [rip + 0x98c5c8e], eax ; [0xeeebea0]
    0x5626212 | 0f 8f 85 05 00 00                  | jg 0x562679d
    L_0x5626218:
    0x5626218 | 0f 57 c0                           | xorps xmm0, xmm0
    0x562621b | 66 0f 7f 45 30                     | movdqa xmmword ptr [rbp + 0x30], xmm0
    0x5626220 | 0f 57 c9                           | xorps xmm1, xmm1
    0x5626223 | 66 0f 7f 4d 40                     | movdqa xmmword ptr [rbp + 0x40], xmm1
    0x5626228 | 66 0f 6f 05 20 22 80 04            | movdqa xmm0, xmmword ptr [rip + 0x4802220] ; {0x0, 0xffffffffffffffff} [0x9e28450]
    0x5626230 | 66 0f 7f 45 50                     | movdqa xmmword ptr [rbp + 0x50], xmm0
    0x5626235 | 66 0f 7f 4d 60                     | movdqa xmmword ptr [rbp + 0x60], xmm1
    0x562623a | 33 ff                              | xor edi, edi
    0x562623c | 48 89 7d 70                        | mov qword ptr [rbp + 0x70], rdi
    0x5626240 | 48 89 7d 78                        | mov qword ptr [rbp + 0x78], rdi
    0x5626244 | 48 89 bd 80 00 00 00               | mov qword ptr [rbp + 0x80], rdi
    0x562624b | 48 89 bd 88 00 00 00               | mov qword ptr [rbp + 0x88], rdi
    0x5626252 | 89 bd 90 00 00 00                  | mov dword ptr [rbp + 0x90], edi
    0x5626258 | 48 89 bd 98 00 00 00               | mov qword ptr [rbp + 0x98], rdi
    0x562625f | 48 89 bd a0 00 00 00               | mov qword ptr [rbp + 0xa0], rdi
    0x5626266 | 40 88 7c 24 20                     | mov byte ptr [rsp + 0x20], dil
    0x562626b | 45 33 c9                           | xor r9d, r9d
    0x562626e | 4c 8d 47 ff                        | lea r8, [rdi - 0x1]
    0x5626272 | 48 8b 15 1f 5c 8c 09               | mov rdx, qword ptr [rip + 0x98c5c1f] ; [0xeeebe98]
    0x5626279 | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x562627d | e8 be 06 f1 fd                     | call 0x3536940
    0x5626282 | 90                                 | nop
    0x5626283 | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x562628a | 40 38 78 15                        | cmp byte ptr [rax + 0x15], dil
    0x562628e | 74 06                              | je 0x5626296
    0x5626290 | 44 8d 47 03                        | lea r8d, [rdi + 0x3]
    0x5626294 | eb 0e                              | jmp 0x56262a4
    L_0x5626296:
    0x5626296 | 44 8b c7                           | mov r8d, edi
    0x5626299 | 40 38 78 14                        | cmp byte ptr [rax + 0x14], dil
    0x562629d | 41 0f 95 c0                        | setne r8b
    0x56262a1 | 41 ff c0                           | inc r8d
    L_0x56262a4:
    0x56262a4 | 41 83 c0 02                        | add r8d, 0x2
    0x56262a8 | 0f b6 4e 0d                        | movzx ecx, byte ptr [rsi + 0xd]
    0x56262ac | 41 d3 e0                           | shl r8d, cl
    0x56262af | 48 8d 54 24 68                     | lea rdx, [rsp + 0x68]
    0x56262b4 | 48 8d 4e 10                        | lea rcx, [rsi + 0x10]
    0x56262b8 | e8 43 de 3e ff                     | call 0x4a14100
    0x56262bd | 48 8b 8e c0 00 00 00               | mov rcx, qword ptr [rsi + 0xc0]
    0x56262c4 | 48 8b 01                           | mov rax, qword ptr [rcx]
    0x56262c7 | 44 0f b6 4e 0d                     | movzx r9d, byte ptr [rsi + 0xd]
    0x56262cc | c7 44 24 28 02 00 00 00            | mov dword ptr [rsp + 0x28], 0x2
    0x56262d4 | c7 44 24 20 01 00 00 00            | mov dword ptr [rsp + 0x20], 0x1
    0x56262dc | 4c 8d 44 24 68                     | lea r8, [rsp + 0x68]
    0x56262e1 | 48 8d 95 d0 00 00 00               | lea rdx, [rbp + 0xd0]
    0x56262e8 | ff 50 20                           | call qword ptr [rax + 0x20]
    0x56262eb | 90                                 | nop
    0x56262ec | 83 bd e8 00 00 00 00               | cmp dword ptr [rbp + 0xe8], 0x0
    0x56262f3 | 75 37                              | jne 0x562632c
    0x56262f5 | 41 c6 86 48 02 00 00 00            | mov byte ptr [r14 + 0x248], 0x0
    0x56262fd | 48 8d 85 f0 00 00 00               | lea rax, [rbp + 0xf0]
    0x5626304 | 48 8b 8d e0 00 00 00               | mov rcx, qword ptr [rbp + 0xe0]
    0x562630b | 48 3b c8                           | cmp rcx, rax
    0x562630e | 74 06                              | je 0x5626316
    0x5626310 | e8 8b e2 c8 fe                     | call 0x42b45a0
    0x5626315 | 90                                 | nop
    L_0x5626316:
    0x5626316 | 45 33 c0                           | xor r8d, r8d
    0x5626319 | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x562631d | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x5626321 | e8 8a 1b f1 fd                     | call 0x3537eb0
    0x5626326 | 90                                 | nop
    0x5626327 | e9 3d 04 00 00                     | jmp 0x5626769
    L_0x562632c:
    0x562632c | 33 c0                              | xor eax, eax
    0x562632e | 48 89 85 30 01 00 00               | mov qword ptr [rbp + 0x130], rax
    0x5626335 | 48 89 bd 38 01 00 00               | mov qword ptr [rbp + 0x138], rdi
    0x562633c | 48 89 bd 40 01 00 00               | mov qword ptr [rbp + 0x140], rdi
    0x5626343 | 89 bd 48 01 00 00                  | mov dword ptr [rbp + 0x148], edi
    0x5626349 | 48 8d 8d 50 01 00 00               | lea rcx, [rbp + 0x150]
    0x5626350 | e8 ab c2 3e ff                     | call 0x4a12600
    0x5626355 | 90                                 | nop
    0x5626356 | 0f 57 c0                           | xorps xmm0, xmm0
    0x5626359 | 0f 11 85 a8 01 00 00               | movups xmmword ptr [rbp + 0x1a8], xmm0
    0x5626360 | 48 89 bd a8 01 00 00               | mov qword ptr [rbp + 0x1a8], rdi
    0x5626367 | 48 89 bd b0 01 00 00               | mov qword ptr [rbp + 0x1b0], rdi
    0x562636e | c7 85 b8 01 00 00 ff ff 7f 7f      | mov dword ptr [rbp + 0x1b8], 0x7f7fffff
    0x5626378 | c7 85 bc 01 00 00 ff ff 7f 7f      | mov dword ptr [rbp + 0x1bc], 0x7f7fffff
    0x5626382 | 0f 28 0d 17 54 01 05               | movaps xmm1, xmmword ptr [rip + 0x5015417] ; {0xff7fffff7f7fffff, 0xff7fffffff7fffff} [0xa63b7a0]
    0x5626389 | 0f 29 8d c0 01 00 00               | movaps xmmword ptr [rbp + 0x1c0], xmm1
    0x5626390 | 0f 29 85 d0 01 00 00               | movaps xmmword ptr [rbp + 0x1d0], xmm0
    0x5626397 | 0f 57 c9                           | xorps xmm1, xmm1
    0x562639a | 0f 29 8d e0 01 00 00               | movaps xmmword ptr [rbp + 0x1e0], xmm1
    0x56263a1 | 33 d2                              | xor edx, edx
    0x56263a3 | 41 b8 80 01 00 00                  | mov r8d, 0x180
    0x56263a9 | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x56263b0 | e8 81 07 50 03                     | call 0x8b26b36 ; VCRUNTIME140!memset
    0x56263b5 | 4c 8d 05 74 06 82 ff               | lea r8, [rip - 0x7df98c] ; [0x4e46a30]
    0x56263bc | ba 03 00 00 00                     | mov edx, 0x3
    0x56263c1 | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x56263c8 | e8 43 59 ff ff                     | call 0x561bd10
    0x56263cd | 48 89 bd 70 03 00 00               | mov qword ptr [rbp + 0x370], rdi
    0x56263d4 | 0f 10 44 24 68                     | movups xmm0, xmmword ptr [rsp + 0x68]
    0x56263d9 | 0f 11 85 34 01 00 00               | movups xmmword ptr [rbp + 0x134], xmm0
    0x56263e0 | f2 0f 10 4c 24 78                  | movsd xmm1, qword ptr [rsp + 0x78]
    0x56263e6 | f2 0f 11 8d 44 01 00 00            | movsd qword ptr [rbp + 0x144], xmm1
    0x56263ee | 8b 85 d0 00 00 00                  | mov eax, dword ptr [rbp + 0xd0]
    0x56263f4 | 48 8d 95 e0 00 00 00               | lea rdx, [rbp + 0xe0]
    0x56263fb | 48 8d 8d 60 01 00 00               | lea rcx, [rbp + 0x160]
    0x5626402 | 89 85 50 01 00 00                  | mov dword ptr [rbp + 0x150], eax
    0x5626408 | 8b 85 d4 00 00 00                  | mov eax, dword ptr [rbp + 0xd4]
    0x562640e | 89 85 54 01 00 00                  | mov dword ptr [rbp + 0x154], eax
    0x5626414 | 8b 85 d8 00 00 00                  | mov eax, dword ptr [rbp + 0xd8]
    0x562641a | 89 85 58 01 00 00                  | mov dword ptr [rbp + 0x158], eax
    0x5626420 | 8b 85 dc 00 00 00                  | mov eax, dword ptr [rbp + 0xdc]
    0x5626426 | 89 85 5c 01 00 00                  | mov dword ptr [rbp + 0x15c], eax
    0x562642c | 80 3d c5 c7 a6 08 00               | cmp byte ptr [rip + 0x8a6c7c5], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x5626433 | 74 07                              | je 0x562643c
    0x5626435 | e8 96 e6 47 fb                     | call 0xaa4ad0
    0x562643a | eb 05                              | jmp 0x5626441
    L_0x562643c:
    0x562643c | e8 3f 86 75 fb                     | call 0xd7ea80
    L_0x5626441:
    0x5626441 | 8b 85 20 01 00 00                  | mov eax, dword ptr [rbp + 0x120]
    0x5626447 | 89 85 a0 01 00 00                  | mov dword ptr [rbp + 0x1a0], eax
    0x562644d | 48 8b 8e c0 00 00 00               | mov rcx, qword ptr [rsi + 0xc0]
    0x5626454 | e8 e7 e6 42 ff                     | call 0x4a54b40
    0x5626459 | 44 8b c8                           | mov r9d, eax
    0x562645c | 0f 10 7e 10                        | movups xmm7, xmmword ptr [rsi + 0x10]
    0x5626460 | 0f 29 7d 10                        | movaps xmmword ptr [rbp + 0x10], xmm7
    0x5626464 | f2 0f 10 46 20                     | movsd xmm0, qword ptr [rsi + 0x20]
    0x5626469 | f2 0f 11 45 20                     | movsd qword ptr [rbp + 0x20], xmm0
    0x562646e | 8b c8                              | mov ecx, eax
    0x5626470 | ba 04 00 00 00                     | mov edx, 0x4
    0x5626475 | d3 fa                              | sar edx, cl
    0x5626477 | 48 8b 4d 20                        | mov rcx, qword ptr [rbp + 0x20]
    0x562647b | 48 c1 e9 20                        | shr rcx, 0x20
    0x562647f | 66 0f 6e c1                        | movd xmm0, ecx
    0x5626483 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x5626486 | 66 0f 6e 4d 20                     | movd xmm1, dword ptr [rbp + 0x20]
    0x562648b | 0f 5b c9                           | cvtdq2ps xmm1, xmm1
    0x562648e | 66 0f 6e ea                        | movd xmm5, edx
    0x5626492 | 0f 5b ed                           | cvtdq2ps xmm5, xmm5
    0x5626495 | 0f 28 d5                           | movaps xmm2, xmm5
    0x5626498 | f3 0f 59 d0                        | mulss xmm2, xmm0
    0x562649c | 0f 28 f5                           | movaps xmm6, xmm5
    0x562649f | f3 0f 59 f1                        | mulss xmm6, xmm1
    0x56264a3 | 66 0f 6f c7                        | movdqa xmm0, xmm7
    0x56264a7 | 66 0f 73 d8 08                     | psrldq xmm0, 0x8
    0x56264ac | 66 48 0f 7e c0                     | movq rax, xmm0
    0x56264b1 | 48 c1 e8 20                        | shr rax, 0x20
    0x56264b5 | 66 0f 6e e0                        | movd xmm4, eax
    0x56264b9 | 0f 5b e4                           | cvtdq2ps xmm4, xmm4
    0x56264bc | f3 0f 59 e5                        | mulss xmm4, xmm5
    0x56264c0 | f3 0f 11 54 24 4c                  | movss dword ptr [rsp + 0x4c], xmm2
    0x56264c6 | 66 0f 6f c7                        | movdqa xmm0, xmm7
    0x56264ca | 66 0f 73 d8 08                     | psrldq xmm0, 0x8
    0x56264cf | 66 0f 7e c0                        | movd eax, xmm0
    0x56264d3 | 66 0f 6e c8                        | movd xmm1, eax
    0x56264d7 | 0f 5b c9                           | cvtdq2ps xmm1, xmm1
    0x56264da | 66 48 0f 7e f8                     | movq rax, xmm7
    0x56264df | 48 c1 e8 20                        | shr rax, 0x20
    0x56264e3 | 66 0f 6e c0                        | movd xmm0, eax
    0x56264e7 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x56264ea | 0f 28 dd                           | movaps xmm3, xmm5
    0x56264ed | f3 0f 59 d9                        | mulss xmm3, xmm1
    0x56264f1 | 0f 28 d5                           | movaps xmm2, xmm5
    0x56264f4 | f3 0f 59 d0                        | mulss xmm2, xmm0
    0x56264f8 | 66 0f 7e f8                        | movd eax, xmm7
    0x56264fc | 66 0f 6e c0                        | movd xmm0, eax
    0x5626500 | 0f 5b c0                           | cvtdq2ps xmm0, xmm0
    0x5626503 | f3 0f 59 c5                        | mulss xmm0, xmm5
    0x5626507 | f3 0f 11 5c 24 40                  | movss dword ptr [rsp + 0x40], xmm3
    0x562650d | 0f 14 c2                           | unpcklps xmm0, xmm2
    0x5626510 | f2 0f 11 44 24 38                  | movsd qword ptr [rsp + 0x38], xmm0
    0x5626516 | 0f 28 c8                           | movaps xmm1, xmm0
    0x5626519 | 8b 44 24 40                        | mov eax, dword ptr [rsp + 0x40]
    0x562651d | 89 44 24 58                        | mov dword ptr [rsp + 0x58], eax
    0x5626521 | 0f 28 c4                           | movaps xmm0, xmm4
    0x5626524 | 0f 14 c6                           | unpcklps xmm0, xmm6
    0x5626527 | f2 0f 11 44 24 44                  | movsd qword ptr [rsp + 0x44], xmm0
    0x562652d | f2 0f 11 44 24 5c                  | movsd qword ptr [rsp + 0x5c], xmm0
    0x5626533 | 8b 44 24 4c                        | mov eax, dword ptr [rsp + 0x4c]
    0x5626537 | 89 44 24 64                        | mov dword ptr [rsp + 0x64], eax
    0x562653b | 0f 10 44 24 50                     | movups xmm0, xmmword ptr [rsp + 0x50]
    0x5626540 | f2 0f 10 c1                        | movsd xmm0, xmm1
    0x5626544 | 0f 11 85 b8 01 00 00               | movups xmmword ptr [rbp + 0x1b8], xmm0
    0x562654b | f2 0f 10 44 24 60                  | movsd xmm0, qword ptr [rsp + 0x60]
    0x5626551 | f2 0f 11 85 c8 01 00 00            | movsd qword ptr [rbp + 0x1c8], xmm0
    0x5626559 | 41 b0 04                           | mov r8b, 0x4
    0x562655c | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x5626563 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x5626567 | 74 05                              | je 0x562656e
    0x5626569 | 44 0f b6 46 0c                     | movzx r8d, byte ptr [rsi + 0xc]
    L_0x562656e:
    0x562656e | 48 8d 54 24 68                     | lea rdx, [rsp + 0x68]
    0x5626573 | 48 8d 8d b0 00 00 00               | lea rcx, [rbp + 0xb0]
    0x562657a | e8 c1 af ff ff                     | call 0x5621540
    0x562657f | 0f 10 10                           | movups xmm2, xmmword ptr [rax]
    0x5626582 | 0f 10 58 10                        | movups xmm3, xmmword ptr [rax + 0x10]
    0x5626586 | f3 0f 11 95 d0 01 00 00            | movss dword ptr [rbp + 0x1d0], xmm2
    0x562658e | 0f 28 c2                           | movaps xmm0, xmm2
    0x5626591 | 0f c6 c2 55                        | shufps xmm0, xmm2, 0x55
    0x5626595 | f3 0f 11 85 d4 01 00 00            | movss dword ptr [rbp + 0x1d4], xmm0
    0x562659d | 0f 28 ca                           | movaps xmm1, xmm2
    0x56265a0 | 0f c6 ca aa                        | shufps xmm1, xmm2, 0xaa
    0x56265a4 | f3 0f 11 8d d8 01 00 00            | movss dword ptr [rbp + 0x1d8], xmm1
    0x56265ac | 0f c6 d2 ff                        | shufps xmm2, xmm2, 0xff
    0x56265b0 | f3 0f 11 95 dc 01 00 00            | movss dword ptr [rbp + 0x1dc], xmm2
    0x56265b8 | f3 0f 11 9d e0 01 00 00            | movss dword ptr [rbp + 0x1e0], xmm3
    0x56265c0 | 0f 28 c3                           | movaps xmm0, xmm3
    0x56265c3 | 0f c6 c3 55                        | shufps xmm0, xmm3, 0x55
    0x56265c7 | f3 0f 11 85 e4 01 00 00            | movss dword ptr [rbp + 0x1e4], xmm0
    0x56265cf | 0f 28 cb                           | movaps xmm1, xmm3
    0x56265d2 | 0f c6 cb aa                        | shufps xmm1, xmm3, 0xaa
    0x56265d6 | f3 0f 11 8d e8 01 00 00            | movss dword ptr [rbp + 0x1e8], xmm1
    0x56265de | 0f c6 db ff                        | shufps xmm3, xmm3, 0xff
    0x56265e2 | f3 0f 11 9d ec 01 00 00            | movss dword ptr [rbp + 0x1ec], xmm3
    0x56265ea | 48 8b 86 c0 00 00 00               | mov rax, qword ptr [rsi + 0xc0]
    0x56265f1 | 80 78 15 00                        | cmp byte ptr [rax + 0x15], 0x0
    0x56265f5 | 0f 85 bd 00 00 00                  | jne 0x56266b8
    0x56265fb | 0f b6 46 0c                        | movzx eax, byte ptr [rsi + 0xc]
    0x56265ff | ff c0                              | inc eax
    0x5626601 | 83 f8 05                           | cmp eax, 0x5
    0x5626604 | 0f 83 ae 00 00 00                  | jae 0x56266b8
    0x562660a | 48 8d 9d 18 02 00 00               | lea rbx, [rbp + 0x218]
    0x5626611 | 0f 1f 40 00                        | nop
    0x5626615 | 66 66 66 0f 1f 84 00 00 00 00 00   | nop
    L_0x5626620:
    0x5626620 | 44 0f b6 c7                        | movzx r8d, dil
    0x5626624 | 48 8b d6                           | mov rdx, rsi
    0x5626627 | 48 8d 4d 80                        | lea rcx, [rbp - 0x80]
    0x562662b | e8 e0 01 00 00                     | call 0x5626810
    0x5626630 | 90                                 | nop
    0x5626631 | 80 7d 00 00                        | cmp byte ptr [rbp], 0x0
    0x5626635 | 74 5a                              | je 0x5626691
    0x5626637 | 48 8d 4b 08                        | lea rcx, [rbx + 0x8]
    0x562663b | 0f b6 45 80                        | movzx eax, byte ptr [rbp - 0x80]
    0x562663f | 0f 10 45 84                        | movups xmm0, xmmword ptr [rbp - 0x7c]
    0x5626643 | f2 0f 10 4d 94                     | movsd xmm1, qword ptr [rbp - 0x6c]
    0x5626648 | 48 8d 55 b0                        | lea rdx, [rbp - 0x50]
    0x562664c | 88 43 d8                           | mov byte ptr [rbx - 0x28], al
    0x562664f | 0f 11 43 dc                        | movups xmmword ptr [rbx - 0x24], xmm0
    0x5626653 | 8b 45 a0                           | mov eax, dword ptr [rbp - 0x60]
    0x5626656 | f2 0f 11 4b ec                     | movsd qword ptr [rbx - 0x14], xmm1
    0x562665b | 89 43 f8                           | mov dword ptr [rbx - 0x8], eax
    0x562665e | 8b 45 a4                           | mov eax, dword ptr [rbp - 0x5c]
    0x5626661 | 89 43 fc                           | mov dword ptr [rbx - 0x4], eax
    0x5626664 | 8b 45 a8                           | mov eax, dword ptr [rbp - 0x58]
    0x5626667 | 89 03                              | mov dword ptr [rbx], eax
    0x5626669 | 8b 45 ac                           | mov eax, dword ptr [rbp - 0x54]
    0x562666c | 89 43 04                           | mov dword ptr [rbx + 0x4], eax
    0x562666f | 80 3d 82 c5 a6 08 00               | cmp byte ptr [rip + 0x8a6c582], 0x0 ; FFlagSmoothClusterChunkGenMoveVoxelBoxes
    0x5626676 | 74 07                              | je 0x562667f
    0x5626678 | e8 53 e4 47 fb                     | call 0xaa4ad0
    0x562667d | eb 05                              | jmp 0x5626684
    L_0x562667f:
    0x562667f | e8 fc 83 75 fb                     | call 0xd7ea80
    L_0x5626684:
    0x5626684 | 8b 45 f0                           | mov eax, dword ptr [rbp - 0x10]
    0x5626687 | 89 43 48                           | mov dword ptr [rbx + 0x48], eax
    0x562668a | 0f b6 45 f8                        | movzx eax, byte ptr [rbp - 0x8]
    0x562668e | 88 43 50                           | mov byte ptr [rbx + 0x50], al
    L_0x5626691:
    0x5626691 | 80 7d 00 00                        | cmp byte ptr [rbp], 0x0
    0x5626695 | 74 12                              | je 0x56266a9
    0x5626697 | 48 8d 45 c0                        | lea rax, [rbp - 0x40]
    0x562669b | 48 8b 4d b0                        | mov rcx, qword ptr [rbp - 0x50]
    0x562669f | 48 3b c8                           | cmp rcx, rax
    0x56266a2 | 74 05                              | je 0x56266a9
    0x56266a4 | e8 f7 de c8 fe                     | call 0x42b45a0
    L_0x56266a9:
    0x56266a9 | ff c7                              | inc edi
    0x56266ab | 48 83 eb 80                        | sub rbx, -0x80
    0x56266af | 83 ff 03                           | cmp edi, 0x3
    0x56266b2 | 0f 8c 68 ff ff ff                  | jl 0x5626620
    L_0x56266b8:
    0x56266b8 | 48 8d 95 30 01 00 00               | lea rdx, [rbp + 0x130]
    0x56266bf | 49 8b ce                           | mov rcx, r14
    0x56266c2 | e8 39 a4 ec ff                     | call 0x54f0b00
    0x56266c7 | 41 c6 86 48 02 00 00 01            | mov byte ptr [r14 + 0x248], 0x1
    0x56266cf | 4c 8d 0d 5a 03 82 ff               | lea r9, [rip - 0x7dfca6] ; [0x4e46a30]
    0x56266d6 | ba 80 00 00 00                     | mov edx, 0x80
    0x56266db | 44 8d 42 83                        | lea r8d, [rdx - 0x7d]
    0x56266df | 48 8d 8d f0 01 00 00               | lea rcx, [rbp + 0x1f0]
    0x56266e6 | e8 21 e6 4f 03                     | call 0x8b24d0c
    0x56266eb | 48 8b 9d b0 01 00 00               | mov rbx, qword ptr [rbp + 0x1b0]
    0x56266f2 | 48 85 db                           | test rbx, rbx
    0x56266f5 | 74 2f                              | je 0x5626726
    0x56266f7 | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x56266fc | f0 0f c1 43 08                     | lock xadd dword ptr [rbx + 0x8], eax
    0x5626701 | 83 f8 01                           | cmp eax, 0x1
    0x5626704 | 75 20                              | jne 0x5626726
    0x5626706 | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x5626709 | 48 8b cb                           | mov rcx, rbx
    0x562670c | ff 10                              | call qword ptr [rax]
    0x562670e | b8 ff ff ff ff                     | mov eax, 0xffffffff
    0x5626713 | f0 0f c1 43 0c                     | lock xadd dword ptr [rbx + 0xc], eax
    0x5626718 | 83 f8 01                           | cmp eax, 0x1
    0x562671b | 75 09                              | jne 0x5626726
    0x562671d | 48 8b 03                           | mov rax, qword ptr [rbx]
    0x5626720 | 48 8b cb                           | mov rcx, rbx
    0x5626723 | ff 50 08                           | call qword ptr [rax + 0x8]
    L_0x5626726:
    0x5626726 | 48 8d 85 70 01 00 00               | lea rax, [rbp + 0x170]
    0x562672d | 48 8b 8d 60 01 00 00               | mov rcx, qword ptr [rbp + 0x160]
    0x5626734 | 48 3b c8                           | cmp rcx, rax
    0x5626737 | 74 06                              | je 0x562673f
    0x5626739 | e8 62 de c8 fe                     | call 0x42b45a0
    0x562673e | 90                                 | nop
    L_0x562673f:
    0x562673f | 48 8d 85 f0 00 00 00               | lea rax, [rbp + 0xf0]
    0x5626746 | 48 8b 8d e0 00 00 00               | mov rcx, qword ptr [rbp + 0xe0]
    0x562674d | 48 3b c8                           | cmp rcx, rax
    0x5626750 | 74 06                              | je 0x5626758
    0x5626752 | e8 49 de c8 fe                     | call 0x42b45a0
    0x5626757 | 90                                 | nop
    L_0x5626758:
    0x5626758 | 45 33 c0                           | xor r8d, r8d
    0x562675b | 49 8d 50 ff                        | lea rdx, [r8 - 0x1]
    0x562675f | 48 8d 4d 30                        | lea rcx, [rbp + 0x30]
    0x5626763 | e8 48 17 f1 fd                     | call 0x3537eb0
    0x5626768 | 90                                 | nop
    L_0x5626769:
    0x5626769 | 49 8b c6                           | mov rax, r14
    0x562676c | 48 8b 8d 80 03 00 00               | mov rcx, qword ptr [rbp + 0x380]
    0x5626773 | 48 33 cc                           | xor rcx, rsp
    0x5626776 | e8 25 ea 4f 03                     | call 0x8b251a0 ; __security_check_cookie
    0x562677b | 4c 8d 9c 24 b0 04 00 00            | lea r11, [rsp + 0x4b0]
    0x5626783 | 49 8b 5b 30                        | mov rbx, qword ptr [r11 + 0x30]
    0x5626787 | 49 8b 73 38                        | mov rsi, qword ptr [r11 + 0x38]
    0x562678b | 41 0f 28 73 f0                     | movaps xmm6, xmmword ptr [r11 - 0x10]
    0x5626790 | 41 0f 28 7b e0                     | movaps xmm7, xmmword ptr [r11 - 0x20]
    0x5626795 | 49 8b e3                           | mov rsp, r11
    0x5626798 | 41 5e                              | pop r14
    0x562679a | 5f                                 | pop rdi
    0x562679b | 5d                                 | pop rbp
    0x562679c | c3                                 | ret
    L_0x562679d:
    0x562679d | 48 8d 0d fc 56 8c 09               | lea rcx, [rip + 0x98c56fc] ; [0xeeebea0]
    0x56267a4 | e8 37 ab 9d fa                     | call 0x12e0
    0x56267a9 | 83 3d f0 56 8c 09 ff               | cmp dword ptr [rip + 0x98c56f0], -0x1 ; [0xeeebea0]
    0x56267b0 | 0f 85 62 fa ff ff                  | jne 0x5626218
    0x56267b6 | 48 8d 05 4c 97 02 05               | lea rax, [rip + 0x502974c] ; "readChunk"
    0x56267bd | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x56267c2 | 48 8b 54 24 30                     | mov rdx, qword ptr [rsp + 0x30]
    0x56267c7 | 48 81 ea f9 4a 01 00               | sub rdx, 0x14af9
    0x56267ce | 48 8d 05 6e 28 90 04               | lea rax, [rip + 0x490286e] ; "Render"
    0x56267d5 | 48 89 44 24 30                     | mov qword ptr [rsp + 0x30], rax
    0x56267da | 48 8b 4c 24 30                     | mov rcx, qword ptr [rsp + 0x30]
    0x56267df | 48 81 e9 0b 63 0d 00               | sub rcx, 0xd630b
    0x56267e6 | 41 b1 ff                           | mov r9b, 0xff
    0x56267e9 | 41 b8 ff ff ff ff                  | mov r8d, 0xffffffff
    0x56267ef | e8 dc 0e f1 fd                     | call 0x35376d0
    0x56267f4 | 48 89 05 9d 56 8c 09               | mov qword ptr [rip + 0x98c569d], rax ; [0xeeebe98]
    0x56267fb | 48 8d 0d 9e 56 8c 09               | lea rcx, [rip + 0x98c569e] ; [0xeeebea0]
    0x5626802 | e8 a9 ab 9d fa                     | call 0x13b0
    0x5626807 | e9 0c fa ff ff                     | jmp 0x5626218
  
  === [Sub-Rotina Chamada: 0x54f0600..0x54f086b via call @0x561f597 (Direct Engine Sub-Call)] ===
    struct SubObj_0x54f0600 {
      /* +0x0 */ uint64_t u64_0;
      /* +0x8 */ int32_t s32_8;
      /* +0xc */ uint8_t u8_c;
      /* +0xd */ uint8_t u8_d;
      /* +0x10 */ uint64_t u64_10;
      /* +0x20 */ uint64_t u64_20;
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
    
    auto SubObj_0x54f0600::func_0x54f0600(SubObj_0x54f0600* this, void* param_2) {
      this->u64_0 = param_2->u64_0;
      this->s32_8 = param_2->s32_8;
      this->u8_c = param_2->u8_c;
      this->u8_d = param_2->u8_d;
      memcpy(&this->u64_10, &param_2->u64_10, 16);
      this->u64_20 = param_2->u64_20;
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
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x54f0600..0x54f086b)] ===
    0x54f0600 | f2 0f 10 02                        | movsd xmm0, qword ptr [rdx]
    0x54f0604 | 45 33 c0                           | xor r8d, r8d
    0x54f0607 | f2 0f 11 01                        | movsd qword ptr [rcx], xmm0
    0x54f060b | 8b 42 08                           | mov eax, dword ptr [rdx + 0x8]
    0x54f060e | 89 41 08                           | mov dword ptr [rcx + 0x8], eax
    0x54f0611 | 0f b6 42 0c                        | movzx eax, byte ptr [rdx + 0xc]
    0x54f0615 | 88 41 0c                           | mov byte ptr [rcx + 0xc], al
    0x54f0618 | 0f b6 42 0d                        | movzx eax, byte ptr [rdx + 0xd]
    0x54f061c | 88 41 0d                           | mov byte ptr [rcx + 0xd], al
    0x54f061f | 0f 10 42 10                        | movups xmm0, xmmword ptr [rdx + 0x10]
    0x54f0623 | 0f 11 41 10                        | movups xmmword ptr [rcx + 0x10], xmm0
    0x54f0627 | f2 0f 10 4a 20                     | movsd xmm1, qword ptr [rdx + 0x20]
    0x54f062c | f2 0f 11 49 20                     | movsd qword ptr [rcx + 0x20], xmm1
    0x54f0631 | 0f b7 42 28                        | movzx eax, word ptr [rdx + 0x28]
    0x54f0635 | 66 89 41 28                        | mov word ptr [rcx + 0x28], ax
    0x54f0639 | 0f b6 42 2a                        | movzx eax, byte ptr [rdx + 0x2a]
    0x54f063d | 88 41 2a                           | mov byte ptr [rcx + 0x2a], al
    0x54f0640 | 0f b6 42 2b                        | movzx eax, byte ptr [rdx + 0x2b]
    0x54f0644 | 88 41 2b                           | mov byte ptr [rcx + 0x2b], al
    0x54f0647 | 0f b6 42 2c                        | movzx eax, byte ptr [rdx + 0x2c]
    0x54f064b | 88 41 2c                           | mov byte ptr [rcx + 0x2c], al
    0x54f064e | 8b 42 30                           | mov eax, dword ptr [rdx + 0x30]
    0x54f0651 | 4c 89 41 38                        | mov qword ptr [rcx + 0x38], r8
    0x54f0655 | 4c 89 41 40                        | mov qword ptr [rcx + 0x40], r8
    0x54f0659 | 89 41 30                           | mov dword ptr [rcx + 0x30], eax
    0x54f065c | 48 8b 42 38                        | mov rax, qword ptr [rdx + 0x38]
    0x54f0660 | 48 89 41 38                        | mov qword ptr [rcx + 0x38], rax
    0x54f0664 | 48 8b 42 40                        | mov rax, qword ptr [rdx + 0x40]
    0x54f0668 | 48 89 41 40                        | mov qword ptr [rcx + 0x40], rax
    0x54f066c | 4c 89 42 38                        | mov qword ptr [rdx + 0x38], r8
    0x54f0670 | 4c 89 42 40                        | mov qword ptr [rdx + 0x40], r8
    0x54f0674 | 4c 89 41 48                        | mov qword ptr [rcx + 0x48], r8
    0x54f0678 | 4c 89 41 50                        | mov qword ptr [rcx + 0x50], r8
    0x54f067c | 48 8b 42 48                        | mov rax, qword ptr [rdx + 0x48]
    0x54f0680 | 48 89 41 48                        | mov qword ptr [rcx + 0x48], rax
    0x54f0684 | 48 8b 42 50                        | mov rax, qword ptr [rdx + 0x50]
    0x54f0688 | 48 89 41 50                        | mov qword ptr [rcx + 0x50], rax
    0x54f068c | 4c 89 42 48                        | mov qword ptr [rdx + 0x48], r8
    0x54f0690 | 4c 89 42 50                        | mov qword ptr [rdx + 0x50], r8
    0x54f0694 | 4c 89 41 58                        | mov qword ptr [rcx + 0x58], r8
    0x54f0698 | 4c 89 41 60                        | mov qword ptr [rcx + 0x60], r8
    0x54f069c | 48 8b 42 58                        | mov rax, qword ptr [rdx + 0x58]
    0x54f06a0 | 48 89 41 58                        | mov qword ptr [rcx + 0x58], rax
    0x54f06a4 | 48 8b 42 60                        | mov rax, qword ptr [rdx + 0x60]
    0x54f06a8 | 48 89 41 60                        | mov qword ptr [rcx + 0x60], rax
    0x54f06ac | 4c 89 42 58                        | mov qword ptr [rdx + 0x58], r8
    0x54f06b0 | 4c 89 42 60                        | mov qword ptr [rdx + 0x60], r8
    0x54f06b4 | 4c 89 41 68                        | mov qword ptr [rcx + 0x68], r8
    0x54f06b8 | 4c 89 41 70                        | mov qword ptr [rcx + 0x70], r8
    0x54f06bc | 48 8b 42 68                        | mov rax, qword ptr [rdx + 0x68]
    0x54f06c0 | 48 89 41 68                        | mov qword ptr [rcx + 0x68], rax
    0x54f06c4 | 48 8b 42 70                        | mov rax, qword ptr [rdx + 0x70]
    0x54f06c8 | 48 89 41 70                        | mov qword ptr [rcx + 0x70], rax
    0x54f06cc | 4c 89 42 68                        | mov qword ptr [rdx + 0x68], r8
    0x54f06d0 | 4c 89 42 70                        | mov qword ptr [rdx + 0x70], r8
    0x54f06d4 | 4c 89 41 78                        | mov qword ptr [rcx + 0x78], r8
    0x54f06d8 | 4c 89 81 80 00 00 00               | mov qword ptr [rcx + 0x80], r8
    0x54f06df | 48 8b 42 78                        | mov rax, qword ptr [rdx + 0x78]
    0x54f06e3 | 48 89 41 78                        | mov qword ptr [rcx + 0x78], rax
    0x54f06e7 | 48 8b 82 80 00 00 00               | mov rax, qword ptr [rdx + 0x80]
    0x54f06ee | 48 89 81 80 00 00 00               | mov qword ptr [rcx + 0x80], rax
    0x54f06f5 | 4c 89 42 78                        | mov qword ptr [rdx + 0x78], r8
    0x54f06f9 | 4c 89 82 80 00 00 00               | mov qword ptr [rdx + 0x80], r8
    0x54f0700 | 48 8b 82 88 00 00 00               | mov rax, qword ptr [rdx + 0x88]
    0x54f0707 | 4c 89 81 90 00 00 00               | mov qword ptr [rcx + 0x90], r8
    0x54f070e | 4c 89 81 98 00 00 00               | mov qword ptr [rcx + 0x98], r8
    0x54f0715 | 48 89 81 88 00 00 00               | mov qword ptr [rcx + 0x88], rax
    0x54f071c | 48 8b 82 90 00 00 00               | mov rax, qword ptr [rdx + 0x90]
    0x54f0723 | 48 89 81 90 00 00 00               | mov qword ptr [rcx + 0x90], rax
    0x54f072a | 48 8b 82 98 00 00 00               | mov rax, qword ptr [rdx + 0x98]
    0x54f0731 | 48 89 81 98 00 00 00               | mov qword ptr [rcx + 0x98], rax
    0x54f0738 | 4c 89 82 90 00 00 00               | mov qword ptr [rdx + 0x90], r8
    0x54f073f | 4c 89 82 98 00 00 00               | mov qword ptr [rdx + 0x98], r8
    0x54f0746 | 4c 89 81 a0 00 00 00               | mov qword ptr [rcx + 0xa0], r8
    0x54f074d | 4c 89 81 a8 00 00 00               | mov qword ptr [rcx + 0xa8], r8
    0x54f0754 | 48 8b 82 a0 00 00 00               | mov rax, qword ptr [rdx + 0xa0]
    0x54f075b | 48 89 81 a0 00 00 00               | mov qword ptr [rcx + 0xa0], rax
    0x54f0762 | 48 8b 82 a8 00 00 00               | mov rax, qword ptr [rdx + 0xa8]
    0x54f0769 | 48 89 81 a8 00 00 00               | mov qword ptr [rcx + 0xa8], rax
    0x54f0770 | 4c 89 82 a0 00 00 00               | mov qword ptr [rdx + 0xa0], r8
    0x54f0777 | 4c 89 82 a8 00 00 00               | mov qword ptr [rdx + 0xa8], r8
    0x54f077e | 4c 89 81 b0 00 00 00               | mov qword ptr [rcx + 0xb0], r8
    0x54f0785 | 4c 89 81 b8 00 00 00               | mov qword ptr [rcx + 0xb8], r8
    0x54f078c | 48 8b 82 b0 00 00 00               | mov rax, qword ptr [rdx + 0xb0]
    0x54f0793 | 48 89 81 b0 00 00 00               | mov qword ptr [rcx + 0xb0], rax
    0x54f079a | 48 8b 82 b8 00 00 00               | mov rax, qword ptr [rdx + 0xb8]
    0x54f07a1 | 48 89 81 b8 00 00 00               | mov qword ptr [rcx + 0xb8], rax
    0x54f07a8 | 4c 89 82 b0 00 00 00               | mov qword ptr [rdx + 0xb0], r8
    0x54f07af | 4c 89 82 b8 00 00 00               | mov qword ptr [rdx + 0xb8], r8
    0x54f07b6 | 48 8b 82 c0 00 00 00               | mov rax, qword ptr [rdx + 0xc0]
    0x54f07bd | 48 89 81 c0 00 00 00               | mov qword ptr [rcx + 0xc0], rax
    0x54f07c4 | 48 8b 82 c8 00 00 00               | mov rax, qword ptr [rdx + 0xc8]
    0x54f07cb | 48 89 81 c8 00 00 00               | mov qword ptr [rcx + 0xc8], rax
    0x54f07d2 | 4c 89 81 d0 00 00 00               | mov qword ptr [rcx + 0xd0], r8
    0x54f07d9 | 4c 89 81 d8 00 00 00               | mov qword ptr [rcx + 0xd8], r8
    0x54f07e0 | 48 8b 82 d0 00 00 00               | mov rax, qword ptr [rdx + 0xd0]
    0x54f07e7 | 48 89 81 d0 00 00 00               | mov qword ptr [rcx + 0xd0], rax
    0x54f07ee | 48 8b 82 d8 00 00 00               | mov rax, qword ptr [rdx + 0xd8]
    0x54f07f5 | 48 89 81 d8 00 00 00               | mov qword ptr [rcx + 0xd8], rax
    0x54f07fc | 4c 89 82 d0 00 00 00               | mov qword ptr [rdx + 0xd0], r8
    0x54f0803 | 4c 89 82 d8 00 00 00               | mov qword ptr [rdx + 0xd8], r8
    0x54f080a | 8b 82 e0 00 00 00                  | mov eax, dword ptr [rdx + 0xe0]
    0x54f0810 | 89 81 e0 00 00 00                  | mov dword ptr [rcx + 0xe0], eax
    0x54f0816 | 8b 82 e4 00 00 00                  | mov eax, dword ptr [rdx + 0xe4]
    0x54f081c | 89 81 e4 00 00 00                  | mov dword ptr [rcx + 0xe4], eax
    0x54f0822 | 0f b6 82 e8 00 00 00               | movzx eax, byte ptr [rdx + 0xe8]
    0x54f0829 | 88 81 e8 00 00 00                  | mov byte ptr [rcx + 0xe8], al
    0x54f082f | 4c 89 81 f0 00 00 00               | mov qword ptr [rcx + 0xf0], r8
    0x54f0836 | 4c 89 81 f8 00 00 00               | mov qword ptr [rcx + 0xf8], r8
    0x54f083d | 48 8b 82 f0 00 00 00               | mov rax, qword ptr [rdx + 0xf0]
    0x54f0844 | 48 89 81 f0 00 00 00               | mov qword ptr [rcx + 0xf0], rax
    0x54f084b | 48 8b 82 f8 00 00 00               | mov rax, qword ptr [rdx + 0xf8]
    0x54f0852 | 48 89 81 f8 00 00 00               | mov qword ptr [rcx + 0xf8], rax
    0x54f0859 | 48 8b c1                           | mov rax, rcx
    0x54f085c | 4c 89 82 f0 00 00 00               | mov qword ptr [rdx + 0xf0], r8
    0x54f0863 | 4c 89 82 f8 00 00 00               | mov qword ptr [rdx + 0xf8], r8
    0x54f086a | c3                                 | ret
  
  === [Sub-Rotina Chamada: 0x54f0b00..0x54f0bf3 via call @0x561f5a8 (Direct Engine Sub-Call)] ===
    struct SubObj_0x54f0b00 {
      /* +0x0 */ uint8_t u8_0;
      /* +0x4 */ uint64_t u64_4;
      /* +0x14 */ uint64_t u64_14;
      /* +0x78 */ uint64_t u64_78;
      /* +0x80 */ uint64_t u64_80;
      /* +0x88 */ uint64_t u64_88;
      /* +0x98 */ uint64_t u64_98;
      /* +0xa0 */ uint64_t u64_a0;
      /* +0xb0 */ uint64_t u64_b0;
      /* +0x240 */ uint64_t u64_240;
    };
    
    auto SubObj_0x54f0b00::func_0x54f0b00(SubObj_0x54f0b00* this, void* param_2) {
      this->u8_0 = param_2->u8_0;
      memcpy(&this->u64_4, &param_2->u64_4, 16);
      this->u64_14 = param_2->u64_14;
      call_0x1747890(&this->u64_20, param_2 + 0x20);
      this->u64_78 = param_2->u64_78;
      this->u64_80 = param_2->u64_80;
      param_2->u64_78 = 0;
      param_2->u64_80 = 0;
      memcpy(&this->u64_88, &param_2->u64_88, 16);
      this->u64_98 = param_2->u64_98;
      memcpy(&this->u64_a0, &param_2->u64_a0, 16);
      memcpy(&this->u64_b0, &param_2->u64_b0, 16);
      call_0x8b2526c(&this->u64_c0, param_2 + 0xc0, 128, 3, &sym_0x54efeb0, &sym_0x4e46a30);
      this->u64_240 = param_2->u64_240;
      return this;
    }
  
  === [Instrucoes x86-64 da Sub-Rotina Chamada (0x54f0b00..0x54f0bf3)] ===
    0x54f0b00 | 48 89 5c 24 10                     | mov qword ptr [rsp + 0x10], rbx
    0x54f0b05 | 48 89 4c 24 08                     | mov qword ptr [rsp + 0x8], rcx
    0x54f0b0a | 57                                 | push rdi
    0x54f0b0b | 48 83 ec 30                        | sub rsp, 0x30
    0x54f0b0f | 48 8b da                           | mov rbx, rdx
    0x54f0b12 | 48 8b f9                           | mov rdi, rcx
    0x54f0b15 | 0f b6 02                           | movzx eax, byte ptr [rdx]
    0x54f0b18 | 88 01                              | mov byte ptr [rcx], al
    0x54f0b1a | 0f 10 42 04                        | movups xmm0, xmmword ptr [rdx + 0x4]
    0x54f0b1e | 0f 11 41 04                        | movups xmmword ptr [rcx + 0x4], xmm0
    0x54f0b22 | f2 0f 10 4a 14                     | movsd xmm1, qword ptr [rdx + 0x14]
    0x54f0b27 | f2 0f 11 49 14                     | movsd qword ptr [rcx + 0x14], xmm1
    0x54f0b2c | 48 83 c1 20                        | add rcx, 0x20
    0x54f0b30 | 48 83 c2 20                        | add rdx, 0x20
    0x54f0b34 | e8 57 6d 25 fc                     | call 0x1747890
    0x54f0b39 | 90                                 | nop
    0x54f0b3a | 33 c9                              | xor ecx, ecx
    0x54f0b3c | 48 89 4f 78                        | mov qword ptr [rdi + 0x78], rcx
    0x54f0b40 | 48 89 8f 80 00 00 00               | mov qword ptr [rdi + 0x80], rcx
    0x54f0b47 | 48 8b 43 78                        | mov rax, qword ptr [rbx + 0x78]
    0x54f0b4b | 48 89 47 78                        | mov qword ptr [rdi + 0x78], rax
    0x54f0b4f | 48 8b 83 80 00 00 00               | mov rax, qword ptr [rbx + 0x80]
    0x54f0b56 | 48 89 87 80 00 00 00               | mov qword ptr [rdi + 0x80], rax
    0x54f0b5d | 48 89 4b 78                        | mov qword ptr [rbx + 0x78], rcx
    0x54f0b61 | 48 89 8b 80 00 00 00               | mov qword ptr [rbx + 0x80], rcx
    0x54f0b68 | 0f 10 83 88 00 00 00               | movups xmm0, xmmword ptr [rbx + 0x88]
    0x54f0b6f | 0f 11 87 88 00 00 00               | movups xmmword ptr [rdi + 0x88], xmm0
    0x54f0b76 | f2 0f 10 8b 98 00 00 00            | movsd xmm1, qword ptr [rbx + 0x98]
    0x54f0b7e | f2 0f 11 8f 98 00 00 00            | movsd qword ptr [rdi + 0x98], xmm1
    0x54f0b86 | 0f 10 83 a0 00 00 00               | movups xmm0, xmmword ptr [rbx + 0xa0]
    0x54f0b8d | 0f 11 87 a0 00 00 00               | movups xmmword ptr [rdi + 0xa0], xmm0
    0x54f0b94 | 0f 10 8b b0 00 00 00               | movups xmm1, xmmword ptr [rbx + 0xb0]
    0x54f0b9b | 0f 11 8f b0 00 00 00               | movups xmmword ptr [rdi + 0xb0], xmm1
    0x54f0ba2 | 48 8d 93 c0 00 00 00               | lea rdx, [rbx + 0xc0]
    0x54f0ba9 | 48 8d 8f c0 00 00 00               | lea rcx, [rdi + 0xc0]
    0x54f0bb0 | 48 8d 05 79 5e 95 ff               | lea rax, [rip - 0x6aa187] ; [0x4e46a30]
    0x54f0bb7 | 48 89 44 24 28                     | mov qword ptr [rsp + 0x28], rax
    0x54f0bbc | 48 8d 05 ed f2 ff ff               | lea rax, [rip - 0xd13] ; [0x54efeb0]
    0x54f0bc3 | 48 89 44 24 20                     | mov qword ptr [rsp + 0x20], rax
    0x54f0bc8 | 41 b9 03 00 00 00                  | mov r9d, 0x3
    0x54f0bce | 45 8d 41 7d                        | lea r8d, [r9 + 0x7d]
    0x54f0bd2 | e8 95 46 63 03                     | call 0x8b2526c
    0x54f0bd7 | 48 8b 83 40 02 00 00               | mov rax, qword ptr [rbx + 0x240]
    0x54f0bde | 48 89 87 40 02 00 00               | mov qword ptr [rdi + 0x240], rax
    0x54f0be5 | 48 8b c7                           | mov rax, rdi
    0x54f0be8 | 48 8b 5c 24 48                     | mov rbx, qword ptr [rsp + 0x48]
    0x54f0bed | 48 83 c4 30                        | add rsp, 0x30
    0x54f0bf1 | 5f                                 | pop rdi
    0x54f0bf2 | c3                                 | ret

[Strings .rdata na função]
  * "readTask"  [@rdata 0xa63b660, ref @0x561f870, literal, 8B]
  * "Render"  [@rdata 0x9e52d38, ref @0x561f888, key/identifier]
  * "readChunk_async"  [@rdata 0xa63b420, ref @0x56275f5, literal, 15B]
  * "readChunk"  [@rdata 0xa63b410, ref @0x56267c7, literal, 9B]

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
