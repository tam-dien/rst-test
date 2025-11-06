.. file-id: 65281
.. generated: 2025-11-06T03:45:13.575926Z

Directive Stress Suite
======================

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. code-block:: text

    console.log("hello")
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 75%
.. code-block:: yaml

    key: value
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 1

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_64.png
    :align: center
    :width: 240px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 7

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: yaml

    key: value
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_13.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 9

.. figure:: /images/fig_47.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_69.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.

.. separator: 7

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. figure:: /images/fig_76.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 50%
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. bad123::
    option1: value
   bad_indent_option: oops
