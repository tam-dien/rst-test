.. file-id: 8001
.. generated: 2025-11-06T03:45:02.410471Z

Directive Stress Suite
======================

.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 240px
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 75%

.. separator: 2

.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. code-block:: yaml

    key: value

.. separator: 9

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_72.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 120px
.. figure:: /images/fig_32.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')

.. separator: 7

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 75%
.. figure:: /images/fig_77.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 50%
.. figure:: /images/fig_37.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
