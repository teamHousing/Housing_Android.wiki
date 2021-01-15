**1. 회원가입**

임대인/세입자 선택 화면 -> 인증번호 일치 검사 -> 회원가입 플로우

# UserSelectActivity

`private fun selectTenantButton(){`
        `binding.btnUserselectTenant.setOnClickListener {`
            `binding.btnUserselectTenant.isChecked = !binding.btnUserselectTenant.isChecked`
            `binding.btnUserselectOwner.isChecked = false`
            `//세입자 버튼 선택됐을 때만 다음 버튼 활성화`
            `if(binding.btnUserselectTenant.isChecked){`
                `binding.btnUserselectNext.isEnabled = true`
                `binding.btnUserselectNext.setBackgroundResource(R.drawable.border_orange_fill_200_)`
                `//세입자 타입을 intent로 넘겨주기-> 1 : 세입자, Postman통신할 때 :type 빼고 ~~/1 넣어서 보내주면 됨`
                `//joinActivity로 넘어가기`
                `isTenantValid = 1`
                `binding.btnUserselectNext.setOnClickListener{`
                    `val intent = Intent(this, AuthNumberActivity::class.java)`
                    `intent.putExtra("type", isTenantValid)`
                    `startActivity(intent)`

                `}`
            `}`
            `//세입자 버튼 선택 안됐을 때 다음 버튼 비활성화`
            `else{`
                `binding.btnUserselectNext.isEnabled = false`
                `binding.btnUserselectNext.setBackgroundResource(R.drawable.border_gray_fill_200)`
            `}`
        `}`
    `}`

* 세입자의 경우 isTenantValid=1 저장해서 intent 활용하여 액티비티 간 데이터 전달을 해주었다.
* 세입자 버튼을 선택했을 때만 인증번호 화면으로 넘어가게 했다.

# AuthNumberActivity

`> isTenantValid = intent.getIntExtra("type",1)`

* UserSelectActivity에서 선택된 세입자 타입(1)을 intent로 액티비티 간 데이터를 전달했다.

`binding.btnAuthnumberNext.setOnClickListener{`
            `val authNumber = binding.etAuthnumberAuth.text.toString().toInt()`
            `val call : Call<ResponseAuthNumData> = HousingServiceImpl.service.postAuthCheck(`
                    `RequestAuthNumData(authentication_number = authNumber)`
            `)`

* 인증번호 일치 여부를 확인하는 용도인 동시에 다음 화면으로 전환하는 btnAuthnumberNext를 클릭했을 시 서버 통신을 통해 인증번호 일치 여부를 검사한다.
* 일치하지 않는 경우 경고 메시지와 함께 다음 화면으로 넘어가기 위한 다음 버튼이 활성화되지 않는다.

`val intent = Intent(this@AuthNumberActivity,JoinActivity::class.java)`
                                `isTenantValid = 1`
                                `intent.putExtra("type", isTenantValid)`
                                `//입력받은 인증번호 서버 통신 성공 시 intent로 가져가기`
                                `intent.putExtra("auth_num", binding.etAuthnumberAuth.text.toString().toInt())`
                                `startActivity(intent)`
* UserSelectActivity에서 가져왔던 isTenantValid 값과 인증번호 값을 intent를 통해 JoinActivity까지 전달해주었다.

# JoinActivity


`val call : Call<ResponseJoinData> = HousingServiceImpl.service.postJoin(`
                    `RequestJoinData(authentication_number = authnumber, user_name = user_name, age = age,email = email,`
                            `password = password))`
* 회원가입을 위한 정보 입력 시, RequestJoinData에 정의한 DataClass에 따라 인증번호, 사용자 이름, 나이, 이메일, 비밀번호를 요청한다.

# ResponseJoinData

`data class ResponseJoinData(`
        `val `data`: Data,`
        `val message: String,`
        `val status: Int,`
        `val success: Boolean`
`) {`
    `data class Data(`
            `val authentication_number : Int,`
            `val type : Int,`
            `val email : String,`
            `val password : String`
    `)`
`}`


**2.로그인**

# LoginActivity
`response.takeIf { it.isSuccessful}`
                            `?.body()`
                            `?.let {`
                                `binding.etLoginId.setBackgroundResource(R.drawable.border_black_underline)`
                                `binding.etLoginPw.setBackgroundResource(R.drawable.border_black_underline)`
                                `binding.tvLoginWrong.isVisible = false`

                                `UserTokenManager.setToken(this@LoginActivity, response.body()!!.data.user_token)`
                                `val intent = Intent(this@LoginActivity, MainActivity::class.java)`
                                `startActivity(intent)`

* 서버 통신 성공 시, UserTokenManager.setToken함수를 활용하여 해당 사용자의 user_token을 저장해주었다.

 # UserTokenManager
`object UserTokenManager {`
    `private lateinit var pref:SharedPreferences`

    `fun getToken(context: Context): String{`
        `val sharedPreferences = context.getSharedPreferences("token", Context.MODE_PRIVATE)`
        `return sharedPreferences.getString("token","")?:""`
    `}`

    `fun setToken(context: Context, token: String){`
        `val sharedPreferences = context.getSharedPreferences("token",Context.MODE_PRIVATE)`
        `sharedPreferences`
            `.edit()`
            `.putString("token",token)`
            `.apply()`
    `}`
`}`

**3. 우리집소식 - 공지사항 및 공지사항 상세(자취생)**

# NoticeFragment

`val responseNoticeList = mutableListOf<NoticeData>()`
                            `for(item in it.data.notice){`
                                `responseNoticeList.apply{`
                                    `add(`
                                            `NoticeData(`
                                                    `item.id,`
                                                    `item.notice_title,`
                                                    `item.notice_contents`
                                            `)`
                                    `)`
                                `}`
                            `}`
                            `noticeAdapter.data = responseNoticeList`
                            `noticeAdapter.notifyDataSetChanged()`
* responseNoticeList 변수에 NoticeData 리스트를 넣어주었다. for문을 활용하여 responseNoticeList에 NoticeData 값을 add시킴으로써 서버 통신을 구현했다.
`binding.tvNoticeCnt.text = noticeAdapter.data.size.toString()`
* adapter.data.size.toString()을 활용하여 fragment_notice_xml에 정의해두었던 tv_notice_cnt에 현재 서버에서 받아오는 리스트의 개수를 넣어주었다.

# NoticeDetailActivity
` var title = it.data.notice_title`
                            `var contents = it.data.notice_contents`
                            `var year = it.data.notice_year`
                            `var month = it.data.notice_month`
                            `var day = it.data.notice_day`
                            `var time= it.data.notice_time`
                            `var date = "${year}. ${month}. ${day}"`
                            `var times = "${time}시"`

                            `binding.tvNoticeDetailTitle.text = title`
                            `binding.tvNoticeDetailContent.text = contents`

                            `var responseAddCalendarList = mutableListOf<NoticeDetailData>()`
                            `for(item in it.data.option){`
                                `responseAddCalendarList.apply{`
                                    `add(`
                                            `NoticeDetailData(`
                                                    `date, times`
                                            `)`
                                    `)`
                                `}`
                            `}`

* 앞서 NoticeFragment와 유사하게 RecyclerView를 활용하여 구현했다. for문을 통해 해당 데이터 리스트를 추가하여 하나의 리스트 변수에 넣어주었다.



* 해당 공지사항 카드 뷰를 클릭하면, 공지사항 상세보기 액티비티로 전환된다. 캘린더 추가일정 카드 뷰도 한 화면에 함께 보이게 된다.
