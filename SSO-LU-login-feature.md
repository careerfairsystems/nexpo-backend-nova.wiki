This page will be re-written, it is just to document what needs to be done.
* [nexpo.arkadtlth.se](http://nexpo.arkadtlth.se/) is now verified.

LU metadata: https://idpv4.lu.se/idp/shibboleth

Common proccess for Student verification login: 
1. User enters login
2. User choose the university were they have an account.
3. User is redirected to the university login site with a SAML authentication request
4. User signs in to the usniversity login and is redirected back to you page with a SAML response, containing an SAML assertion.

Ideally would like to cut out step 2. (Should be fine)

_You have tagged SAML in you question so I will explain based on that. If you set up a integration with the universities using SAML, you will need to have software at your end to act as a SAML Service Provider(SP) and the universities will act as SAML Identiy Providers(IdP)._
_The SAML assertion is the proof of authentication and you then validate this and let the user in to your site. The assertion also typically contain information about the user you can use in your application.
_

_To set up this authentication, you will need a SAML SP software. A quick google suggest [this might be something](https://github.com/fangli/django-saml2-auth). You then need to contact the univerities and give them a metadata XML file from your software that tells them about your service. You also get a metadata XML from them that you import in your software to say that you trust them to authenticate users.
_

_All this is ofcourse dependent on that the univerities want to allow you to use them to authenticate users._
Source: https://stackoverflow.com/questions/69096231/how-to-integrate-sso-with-a-university

examples of library: https://github.com/ITfoxtec/ITfoxtec.Identity.Saml2
frontend: https://developer.okta.com/blog/2020/10/23/how-to-authenticate-with-saml-in-aspnet-core-and-csharp
------------------------------------------------------------------------------

## Frontend ##
Can roughly be used like this.
`export const environment = {`
  `production: false,`
  `samlSsoUrl: 'http://localhost:64978/api/Saml/InitiateSingleSignOn?returnurl=http://localhost:4200',`
  `samlSloUrl: 'http://localhost:64978/api/Saml/InitiateSingleLogout?returnurl=http://localhost:4200',`
  `samlAuthUrl: 'http://localhost:64978/api/Authorization',`
  `apiUrl: 'http://localhost:64978/api',`
`}`

`<div *ngIf="isSignedIn">`
            `<span id="your-name">Welcome, {{fullName}}</span>`
            `<a [href]="ssoSignOutUrl" >Logout</a>   `

  `<a [href]="ssoSignOnUrl" *ngIf="!isSignedIn" mat-flat-button color="primary">SSO to the Identity Provider</a>`
  `<div id="signed-in" *ngIf="isSignedIn">You are signed in!</div>`
`</div>`


Need to wait till it's on production to see proper response. So we can fetch attributes and return existing user/register new one.

There is some more logic needed