<div align="center">

# Hallo und Tschüss, Identitätskrise:<br> Formal analysis of attested TLS

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

### Main results

| Property                   	        |  Outcome |
| :--                		            | :--   |
| G-RA1: Integrity of Evidence          | ✅    | 
| G-RA2: Freshness of Evidence          | ✅    |
| G-RA3: Secrecy of Attestation Keys    | ✅    |
| G-C1: Compound Authentication         | ✅    |
| G-C2: Agreement of All Parameters     | ✅    |
| G1 : Correlation of Evidence to `gxy` | ✅    |
| G2 : Correlation of Evidence to `kch` | ✅    |
| G3 : Correlation of Evidence to `kc`  | ✅    |

<div align="left">

### Verification results

See [full diff](https://github.com/telephonicrobotics/formal-spec-id-check/commit/5f1db218eb4402437a18fef492061b6b419a7cbb) for specific changes to original model to achieve these results.

```ocaml
--------------------------------------------------------------
Verification summary:

(**************************************************************************)
(* Reachability props): should all be false (confirms event is reachable) *)
(**************************************************************************)

Query 
     event(ClientFinishedWithID(ID,pubLTK_6,pubAK_5,psk_2,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2)) 
  && event(PreServerFinishedWithBothPub(pubAK_5,psk_2,pubEK_6,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4)) 
  ==> event(ServerChoosesKEX(cr_2,sr_2,DHE_13(WeakDH,e))) 
   || event(ServerChoosesHash(cr',sr',WeakHash)) 
   || event(SentBadElement) 
   || event(LeakedAK(pubAK_5)) 
   || event(LeakedEK(pubEK_6)) 
   || event(LeakedLTK(pubLTK_6)) is false.

Query 
  not (event(ClientStateEv(ev,gxy_2)) && 
       event(ServerStateEv(ev,gxy_2))) 
  is false.

Query 
  not (event(ClientStateEvKch(ev,kch_4)) && 
       event(ServerStateEvKch(ev,kch_4))) 
  is false.

Query 
  not (event(ClientStateEvKc(ev,kc_4)) && 
       event(ServerStateEvKc(ev,kc_4))) 
  is false.

Query 
  not (event(ClientComp(ID_S_4,pubLTK_6,psk_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2,cr_2,sr_2,pubEK_6,dev_state)) && 
       event(PreServerFinishedWithBothPub(pubAK_5,psk_2,pubEK_6,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4)))
  is false.

(**********************************************************************)
(* Agreement of composition (RA + TLS) parameters - should be true *)
(**********************************************************************)
Query 
      inj-event(ClientComp(ID_S_4,pubLTK_6,psk_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2,cr_2,sr_2,pubEK_6,dev_state)) 
  ==> inj-event(PreServerFinishedWithBothPub(pubAK_5,psk_2,pubEK_6,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4)) 
  || event(ServerChoosesKEX(cr_2,sr_2,DHE_13(WeakDH,e))) 
  || event(LeakedAK(pubAK_5)) 
  is true.

(*************************************************************************)
(* G-RA1, G-RA2 Integrity and Freshness of Evidence Key - should be true *)
(*************************************************************************)

Query event(ClientRA2(pubAK_5,pubEK_6,dev_state)) 
  ==> event(ServerRA2(pubAK_5,pubEK_6,dev_state)) 
  || event(LeakedAK(pubAK_5)) 
  is true.

Query inj-event(AcceptedWithPubEK(ev,pubEK_6)) 
  ==> inj-event(SentWithPubEK(ev,pubEK_6)) 
  || event(LeakedAK(pubAK_5)) 
  is true.

(**********************************************************************)
(* G-RA3 Key secrecy - should be true *)
(**********************************************************************)

Query event(ClientFinishedWithID(ID,pubLTK_6,pubAK_5,psk_2,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2)) 
      && attacker(kc_4) 
      ==> event(ServerChoosesKEX(cr_2,sr_2,DHE_13(WeakDH,e))) 
       || event(LeakedAK(pubAK_5)) is true.
       
(**********************************************************************)
(* Binding - should be true *)
(**********************************************************************)

Query event(ClientStateEv(ev,gxy1)) && 
      event(ServerStateEv(ev,gxy2)) 
      ==> gxy1 = gxy2 is true.

Query event(ClientStateEvKch(ev,kch1)) && 
      event(ServerStateEvKch(ev,kch2)) 
      ==> kch1 = kch2 is true.

Query event(ClientStateEvKc(ev,kc1)) && 
      event(ServerStateEvKc(ev,kc2)) 
      ==> kc1 = kc2 is true.

--------------------------------------------------------------
```

### To run

`proverif -lib tls-lib-simple.pvl -lib queries.pvl tls13-multiagent.pv`

### Acknowledgements

This work is a unique adaptation and extension incorporating input from the following prior art:

* [Identity Crisis in Confidential Computing: Formal analysis of attested TLS protocols](https://github.com/CCC-Attestation/formal-spec-id-crisis/tree/main)
* [Intra-handshake.fail (CVE-2026-33697): High-severity CVE in Attested TLS](https://www.researchgate.net/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS)
* [Verified Models and Reference Implementations for the TLS 1.3 Standard Candidate](https://ieeexplore.ieee.org/document/7958594)

Thank you to all involved authors and researchers!

### Copyright and License

Copyright 2026 Sardar et al.
Copyright 2026 Nathanael Ritz.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
