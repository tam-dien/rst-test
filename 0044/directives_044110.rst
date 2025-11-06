.. file-id: 44110
.. generated: 2025-11-06T03:45:09.055940Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_62.png
    :align: right
    :width: 75%

    Performance case.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 50%
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_65.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: bash

    echo hello
.. figure:: /images/fig_46.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. code-block:: bash

    echo hello
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. code-block:: toml

    a = 1
b = 2

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_93.png
    :align: right
    :width: 50%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_72.png
    :align: left
    :width: 50%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 480px
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
