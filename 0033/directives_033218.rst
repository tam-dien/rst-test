.. file-id: 33218
.. generated: 2025-11-06T03:45:07.101273Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/fig_27.png
    :align: right
    :width: 120px

    Performance case.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_28.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. figure:: /images/fig_22.png
    :align: center
    :width: 120px

    Demo figure.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_43.png
    :align: left
    :width: 120px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_80.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_17.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_58.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 4

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 50%

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_10.png
    :align: center
    :width: 50%

    Performance case.
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 240px
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_95.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 75%
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
