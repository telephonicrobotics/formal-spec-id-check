<div align="center">

# Hallo und Tschüss, Identitätskrise:<br> Formal analysis of attested TLS

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

### Main results

| Property                   	        | Prior claims | Our results |
| :--                		            | :--   | :--   |
| G-RA1: Integrity of Evidence          | ✅    | ✅ |
| G-RA2: Freshness of Evidence          | ❌    | ✅ |
| G-RA3: Secrecy of Attestation Keys    | ✅    | ✅ |
| G-C1: Compound Authentication         | ❌    | ✅ |
| G-C2: Agreement of All Parameters     | ❌    | ✅ | 
| G1 : Correlation of Evidence to `gxy` | ✅    | ✅  |
| G2 : Correlation of Evidence to `kch` | ❌    | ✅  |
| G3 : Correlation of Evidence to `kc`  | ❌    | ✅  |

<div align="left">

### To run from project root

`proverif -lib ./TLS-a/tls-lib-simple.pvl -lib ./TLS-a/queries.pvl ./TLS-a/tls13-multiagent.pv`

### Verification results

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
  not (event(ClientFinRecent1WayAgr(ID_S_4,pubLTK_6,psk_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2,cr_2,sr_2)) 
    && event(ClientRANew(NULL_ID,NULL_pubkey,pubAK_5,pubEK_6,dev_state,ev)) && event(ClientStateEvKc(ev,kc_4)) 
    && event(PreServerFinishedWithBothPub(pubAK_5,psk_2,pubEK_6,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4)) 
    && event(ServerRA(ID_S_4,pubKey,pubAK_5,pubEK_6,dev_state,ev))) 
  is false.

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

(************************************************************************)
(* GC-2 Agreement of composition (RA + TLS) parameters - should be true *)
(************************************************************************)

Query 
    inj-event(ClientFinRecent1WayAgr(ID_S_4,pubLTK_6,psk_2,offer_2,mode_2,kc_4,ks_4,ems_4,rms_2,cr_2,sr_2)) 
     && event(ClientRANew(NULL_ID,NULL_pubkey,pubAK_5,pubEK_6,dev_state,ev)) 
     && event(ClientStateEvKc(ev,kc_4)) ==>
   (inj-event(PreServerFinishedWithBothPub(pubAK_5,psk_2,pubEK_6,cr_2,sr_2,offer_2,mode_2,kc_4,ks_4,ems_4)) 
     && event(ServerRA(ID_S_4,pubKey,pubAK_5,pubEK_6,dev_state,ev))) 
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
### Diff

See [full commit diff](https://github.com/telephonicrobotics/formal-spec-id-check/commit/5f1db218eb4402437a18fef492061b6b419a7cbb) to see all changes made to the original model used to achieve the demonstrated results.

```diff
--- original/tls-lib-simple.pvl
+++ updated/tls-lib-simple.pvl
@@ -260,8 +260,8 @@
 fun CH(random,params,random):msg [data].  (* ClientHello *)
 fun SH(random,params):msg [data].  (* ServerHello *)
 (* EncryptedExtensions msg not modelled *)
-(*  CRT(pubEK ,quote    ,selfsign ) *)
-fun CRT(pubkey,bitstring,bitstring):msg [data].  (* Certificate message of TLS *)
+(*  CRT(pubEK ,quote    ,ID_S ) *)
+fun CRT(pubkey,bitstring,identity):msg [data].  (* Certificate message of TLS *)
 fun CV(bitstring):msg [data].  (* CertificateVerify *)
 fun CV_Ext(bitstring,bitstring):msg [data].  (* Extended CertificateVerify *)
 fun FIN(bitstring):msg [data].  (* Finished *)
@@ -418,6 +418,7 @@
 
 free mesg:bitstring [private].
 
+(* See query.pvl for current queries
 (**********************************************************************)
 (* Sanity Checks (Reachability props): should all be false (confirms event is reachable) *)
 (**********************************************************************)
@@ -864,6 +865,16 @@
       event(LeakedAK(pubAK)) ||
       event(LeakedEK(pubEK))
 .
+*)
+
+(* See queries.pvl *)
+event ClientStateEv(bitstring,bitstring).
+event ServerStateEv(bitstring,bitstring).
+
+event ClientStateEvKch(bitstring,ae_key).
+event ServerStateEvKch(bitstring,ae_key).
+
+event ClientStateEvKc(bitstring,ae_key).
+event ServerStateEvKc(bitstring,ae_key).
 
 (********************************************************)
 (* Client *)
@@ -895,16 +906,16 @@
 
   let gxy = e2b(dh_exp(g,gy,x)) in  (* represents (EC)DHE in Key Derivation [Sec. 7.1, RFC8446] *)
   let (hs:bitstring,kch:ae_key,ksh:ae_key,kcm:mac_key,ksm:mac_key) = kdf_hs(es,gxy,log_SH) in
-  in(io,CRT(pubEK,quote,selfsign));  (* receive Certificate message *)
+  in(io,CRT(pubEK,quote,=ID_S));  (* receive Certificate message *)
 
   let (dataSign:bitstring, sig:bitstring) = quote in  (* check quote format *)
     let (ar_rec:random,rdata:bitstring,dev_status1:bitstring) = dataSign in  (* check dataSign format *)
   if ar_rec = ar then  (* check attestation nonce *)
   if verify(pubAK,dataSign,sig) = true then  (* check signatures on Quote *)
   if dev_status1 = dev_statusRef then  (*check measurements against Ref. Values *)
-  if rdata = hash(hash_algo,p2b(pubEK)) then  (* compare hashes *)
+  if rdata = (log_SH,pubEK,ID_S) then  (* compare hashes *)
   (* event Appraised(log_SH); *)
   (* event AcceptedRdata(dev_status1); *)
-  let log_CRT = (log_SH,CRT(pubEK,quote,selfsign)) in  (* after this step, log_CRT contains sent ClientHello || received ServerHello || received Certificate *)
+  let log_CRT = (log_SH,CRT(pubEK,quote,ID_S)) in  (* after this step, log_CRT contains sent ClientHello || received ServerHello || received Certificate *)
 
   in(io,CV(s));  (* receive CertificateVerify message *)
   if verify(pubEK,hash(shash_algo,log_CRT),s) = true then  (* log_CRT contains msgs up to Certificate *)
@@ -938,6 +949,9 @@
     event ClientRAWithoutAK(pubEK,dev_status1,quote);    
     event ClientRANew(NULL_ID,NULL_pubkey,pubAK,pubEK,dev_status1,quote);
     event ClientID(ID_S,gxy);
+    event ClientStateEvKc(quote,kc);    
+    event ClientStateEvKch(quote,kch);
+    event ClientStateEv(quote,gxy);
     (* insert clientSession(cr,sr,psk,offer,mode,kc,ks,ems,rms);  kc and ks are passed to appData via this table *)
     out(io,FIN(m2))  (* send ClientFinished message *)
 
@@ -978,7 +992,7 @@
   event ServerID(ID_S,gxy);
 
   (* Evidence generation *)
-  let rdata = hash(StrongHash,p2b(pubEK)) in (* rdata = hash(pubEK) *)
+  let rdata = (log_SH,pubEK,ID_S) in (* rdata = hash(pubEK) *)
   (* model of dev_status (measurements): input from adversary *)
   (* Lets the adversary instantiate any desired VM 
       but only the one with correct measurements will be accepted at Verifier *)
@@ -994,8 +1008,8 @@
   event ServerRA(ID_S,pubLTK,pubAK,pubEK,dev_status1,quote);  
   event ServerRA2(pubAK,pubEK,dev_status1);
   event ServerRAWithoutAK(pubEK,dev_status1,quote);
-  out(io,CRT(pubEK,quote,selfsign));  (* Send Certificate message *)
-  let log_CRT = (log_SH,CRT(pubEK,quote,selfsign)) in  (* received ClientHello || sent ServerHello || sent Certificate *)
+  out(io,CRT(pubEK,quote,ID_S));  (* Send Certificate message *)
+  let log_CRT = (log_SH,CRT(pubEK,quote,ID_S)) in  (* received ClientHello || sent ServerHello || sent Certificate *)
 
   (* CertificateVerify message *)
   let sg     = sign(privEK ,hash(hash_algo,log_CRT)) in  (* A signature over the value Transcript-Hash(Handshake Context, Certificate) [Sec. 4.4, RFC8446] using LTK; Handshake Context via first row of table in Sec. 4.4 of RFC8446. log_CRT contains Handshake Context, Certificate. *)
@@ -1021,7 +1035,10 @@
   in(io,FIN(m2));  (* Receive client Finished message *)
   if m2 = hmac(StrongHash,kcm,log_SFIN) then  (* kcm represents kcm; check mac of finished from client *)
     let log_CFIN = (log_SFIN,FIN(m2)) in  (* received ClientHello || sent ServerHello || sent Certificate || sent CertificateVerify || sent ServerFinished || received ClientFinished *)
     let rms =  kdf_psk(ms,log_CFIN) in
-  event ServerFinished(cr,sr,psk,pubLTK,offer,mode,kc,ks,ems,rms)
+  event ServerFinished(cr,sr,psk,pubLTK,offer,mode,kc,ks,ems,rms);
+  event ServerStateEvKc(quote,kc);
+  event ServerStateEvKch(quote,kch);
+  event ServerStateEv(quote,gxy)
   (* insert serverSession(cr,sr,psk,offer,mode,kc,ks,ems,rms);  kc and ks are passed to appData via this table *)
 
 ).
```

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
