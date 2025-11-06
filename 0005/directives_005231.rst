.. file-id: 5231
.. generated: 2025-11-06T03:45:01.909689Z

Directive Stress Suite
======================

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 1

.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_34.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 50%
.. figure:: /images/fig_27.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 480px
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 8

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 480px

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. figure:: /images/fig_28.png
    :align: right
    :width: 75%

    Test only.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.

.. separator: 7

.. code-block:: python

    print('hello')

.. separator: 9

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. figure:: /images/fig_56.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
